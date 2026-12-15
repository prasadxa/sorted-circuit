# 03 — Android integrations, platform limits & policy/law (Sorted / Circuit)

Researched 2026-12-16. Every claim has an inline source; **[Unverified]** = not confirmed from a primary/official source in this session. "Inference" = our reasoning, not a sourced fact. Not legal advice.

## TL;DR

- **Target OS is likely Android 17, not 16.** iQOO 16 launched in China on "Android 17 with OriginOS 7" ([Gizbot](https://www.gizbot.com/mobile/news/iqoo-16-launched-snapdragon-8-elite-extreme-gen-6-8400mah-battery-165hz-display-android-17-128859.html)); India launch is 7 Jan 2027 ([Gizbot](https://www.gizbot.com/mobile/news/iqoo-announces-launch-date-for-iqoo-16-and-iqoo-16s-in-india-what-to-expect-130143.html)). Indian build OS **[Unverified]**: check `Build.VERSION.SDK_INT` on the hackathon unit.
- **Lowest-risk surfaces:** notification listener and one-tap quick reply, `CallScreeningService`, share-sheet intents, deep links (Uber, Ola, `upi://pay`, `wa.me`), Swiggy's official MCP, and IR via `ConsumerIrManager`.
- **Biggest Play Store blocker:** using AccessibilityService to tap through Blinkit and similar apps under LLM control. Play prohibits Accessibility API use that lets an app "autonomously initiate, plan, and execute actions" ([Play Accessibility policy](https://support.google.com/googleplay/android-developer/answer/10964491?hl=en)). It is fine as a sideloaded demo, but don't ship it.
- **SMS and call log access** is only for default SMS, Phone or Assistant apps, plus a short list of exceptions ([Play SMS/Call Log policy](https://support.google.com/googleplay/android-developer/answer/10208820?hl=en)). Android 17 also holds back SMS that contain OTPs for 3 hours (details in §5).

---

## 0. Target device: iQOO 16 / OriginOS

- China model: Android 17 and OriginOS 7 ([Gizbot](https://www.gizbot.com/mobile/news/iqoo-16-launched-snapdragon-8-elite-extreme-gen-6-8400mah-battery-165hz-display-android-17-128859.html)). Its predecessor, the iQOO 15, shipped in India on Android 16 / OriginOS 6 ([Business Standard](https://www.business-standard.com/technology/gadgets/iqoo-15-launch-snapdragon-8-elite-gen5-originos-india-125112600468_1.html)).
- **IR blaster.** The iQOO 15 has one plus a Smart Remote app ([Beebom](https://gadgets.beebom.com/news/iqoo-15-launched-in-india)). Spec aggregators list an IR blaster for the iQOO 16 ([91mobiles listing](https://www.91mobiles.com/iqoo-16-price-in-india?ty=specs)), and Gizbot only mentions "an infrared sensor". So: **[Unverified]**. Call `hasIrEmitter()` on the device.
- **OEM background killing.** vivo/OriginOS has Autostart and "High background power consumption" toggles ([OEM notes](https://www.mintlify.com/ivangonzalezg/react-native-background-guardian/concepts/oem-restrictions)). Dontkillmyapp says vivo's restrictions "have not been fully uncovered yet" ([dontkillmyapp](https://dontkillmyapp.com/vivo)). Build an onboarding screen that deep-links the user to these settings, and log every time a listener disconnects. Whether OriginOS kills notification listeners or accessibility services specifically is **[Unverified]**.

## 1. NotificationListenerService: reading WhatsApp/SMS notifications and quick reply

**How it works.** Declare a service protected by `BIND_NOTIFICATION_LISTENER_SERVICE`. It can then call `getActiveNotifications()` and receive callbacks ([API ref](https://developer.android.com/reference/android/service/notification/NotificationListenerService)). To reply, find the `Notification.Action` that carries a `RemoteInput`, fill the result key, and fire its PendingIntent ([community answer](https://kiwix.lema.org/stackoverflow.com_en_all_2023-11/a/57306364)).

**Limits.**
- **OTP redaction (Android 15+).** "Android will stop untrusted apps that implement a NotificationListenerService from reading unredacted content from notifications where an OTP has been detected." Companion-device apps are exempt ([Android 15 changes](https://developer.android.com/about/versions/15/behavior-changes-all)). Untrusted listeners see "Sensitive notification content hidden" ([KDE bug](https://bugs.kde.org/show_bug.cgi?id=497676)). The bypass permission `RECEIVE_SENSITIVE_NOTIFICATIONS` is `role|signature` ([Android Authority](https://www.androidauthority.com/android-15-sensitive-notifications-3416414)), so a normal app can't get it.
- **Screen sharing hides notifications.** Notification content is hidden while the screen is shared. There is a Developer Option, "Disable screen share protections", for demos ([Android 15 changes](https://developer.android.com/about/versions/15/behavior-changes-all)). **Demo tip:** turn it on if you cast the phone to a projector.
- **Restricted settings.** Sideloaded apps are blocked from Notification Listener and Accessibility until the user taps "Allow restricted settings" ([Google Help](https://support.google.com/android/answer/12623953?hl=en); [Android Authority](https://androidauthority.com/android-15-restricted-settings-sideloading-3481098)).
- **WhatsApp quick reply.** Community libraries report auto-replying to `com.whatsapp` through its notification actions ([Reflex](https://github.com/devsonflutter/reflex)). Bundled notifications (more than 2 unread chats) can come back with no actions ([community report](https://kaweah.freedombox.rocks/kiwix/stackoverflow.com_en_all_2023-11/questions/40369508/how-to-utilize-android-nougat-s-direct-reply-feature-with-a-notificationlisten)). Whether this works on current WhatsApp is **[Unverified]**: test on the device on day 1.

**Policy risk.**
- WhatsApp's Terms prohibit "bulk messaging, auto-messaging, auto-dialing" ([WhatsApp ToS](https://www.whatsapp.com/legal/terms-of-service)). A reply the user approves with a tap is defensible; a silent auto-reply is not (inference).
- Play requires an in-app prominent disclosure and an affirmative consent action for sensitive APIs ([Play disclosure guide](https://support.google.com/googleplay/android-developer/answer/11150561?hl=en)). A dedicated Play declaration form for notification listeners **[Unverified]**.

## 2. WhatsApp voice notes

- **Scoped storage.** Reading another app's media needs the matching permission (`READ_MEDIA_AUDIO`), and "the files must reside in" the MediaStore Images, Video or Audio collections. The Audio collection is built from `Alarms/`, `Music/`, `Notifications/`, `Podcasts/`, `Ringtones/` and `Recordings/` ([Android media docs](https://developer.android.com/training/data-storage/shared/media)). WhatsApp keeps voice notes in a hidden folder ([WhatsApp FAQ via search](https://faq.whatsapp.com/1436677150190242/?cms_platform=android)). That path is outside those collections, so MediaStore access is **unlikely (inference; exact path and .nomedia behaviour [Unverified])**.
- **"All files access" is not an option.** Play does not permit `MANAGE_EXTERNAL_STORAGE` for media access ([Play policy](https://support.google.com/googleplay/android-developer/answer/10467955?hl=en)).
- **Realistic demo:** the user shares the voice note from WhatsApp to Sorted. Sorted receives `ACTION_SEND` with an audio `content://` URI and transcribes it on-device. Whether WhatsApp offers Share for voice notes on this build is **[Unverified]**: test it. Android 18 will stop automatically granting URI permissions on `ACTION_SEND`, so senders must set the read flag explicitly ([Android 17 changes](https://developer.android.com/about/versions/17/behavior-changes-all)). We don't control WhatsApp's side, so test on the device.
- **Fallback:** transcribe after the user plays the note out loud. This is weaker, and Android 17 restricts background audio APIs ([Android 17 changes](https://developer.android.com/about/versions/17/behavior-changes-all)).

## 3. AccessibilityService automation (Blinkit, Zepto and other apps without APIs)

**Play policy** ([Play Accessibility policy](https://support.google.com/googleplay/android-developer/answer/10964491?hl=en)):
- "Any use of the Accessibility API that enables an app to autonomously initiate, plan, and execute actions or decisions is strictly prohibited."
- "deterministic, rule-based automation, where behavior follows a static, human-defined script" is allowed. Actions must serve "a narrow and clearly understood purpose".
- Assistants and automation tools are not accessibility tools, so they need prominent disclosure and an accessibility declaration in Play Console.
- Google restated the prohibition for its November 2025 policy update ([Play policy preview search result](https://support.google.com/googleplay/android-developer/answer/16585319)).
- Falsely setting `isAccessibilityTool=true` gets the app rejected by Play and blocked by Play Protect ([Android Developers Blog, Dec 2025](https://developer.android.com/blog/posts/enhancing-android-security-stop-malware-from-snooping-on-your-app-data)).

**Platform limits:**
- Android 16 adds `accessibilityDataSensitive`. Services that are not accessibility tools are "denied access to that view", and Google recommends it for "payment flows" ([same blog](https://developer.android.com/blog/posts/enhancing-android-security-stop-malware-from-snooping-on-your-app-data)). Expect checkout and UPI screens to be unreadable to us.
- Android 16 beta reportedly blocks enabling Accessibility during an active call ([Android Authority](https://androidauthority.com/android-16-phone-call-protections-3526068)).
- Advanced Protection can reportedly target accessibility apps that are not accessibility tools ([Android Authority](https://www.androidauthority.com/p-3640742/)).
- Android developer verification is live in 4 countries (not India), with a global rollout in 2027. ADB installs stay allowed ([Android Developers Blog](https://developer.android.com/blog/posts/android-developer-verification-rolling-out-to-all-developers-on-play-console-and-android-developer-console?hl=en)), so sideloading for the hackathon is fine.

**Sanctioned alternative.** Android 16+ AppFunctions let apps expose functions to agents. Callers need `EXECUTE_APP_FUNCTIONS` ([AppFunctions](https://developer.android.com/ai/appfunctions)). That permission is reportedly limited to privileged apps on current builds **[Unverified]** ([sample project](https://github.com/FilipFan/AppFunctionsPilot)). Play's AppFunctions policy takes effect 14 Apr 2027 ([Play preview](https://support.google.com/googleplay/android-developer/answer/16585319)).

## 4. Calls: missed-call message, callback reminders, spam labels

**Screening.** `CallScreeningService` is bound only for the app that holds `ROLE_CALL_SCREENING` ([API ref](https://developer.android.com/reference/android/telecom/CallScreeningService)).
- It gets the caller's number (`getHandle()`), but only for numbers that are not in contacts, unless the app holds `READ_CONTACTS`.
- It must respond within 5 seconds.
- It can disallow, reject, silence, or reject-as-missed a call. `setSkipCallLog` only works for carrier or system screening apps ([CallResponse.Builder](https://developer.android.com/reference/android/telecom/CallScreeningService.CallResponse.Builder)).
- **Spam labels:** post our own notification with the label (inference: there's no API to write a label into the system dialer).

**Missed-call detection.**
- `CallStateListener` reports only RINGING, OFFHOOK and IDLE (no number) and needs `READ_PHONE_STATE` ([API ref](https://developer.android.com/reference/android/telephony/TelephonyCallback.CallStateListener)).
- Screening number + RINGING→IDLE with no OFFHOOK = a missed call (inference).
- Alternative: read the dialer's missed-call notification with the listener. The OriginOS dialer's format is **[Unverified]**.

**Sending the "Busy, send me a voice note" message.**
- `SEND_SMS` is limited to the default SMS, Phone or Assistant handler, or exceptions such as "Caller ID, spam detection, and/or spam blocking" and "Device automation". Each exception needs Play approval and must have "no alternative method" ([Play SMS/Call Log policy](https://support.google.com/googleplay/android-developer/answer/10208820?hl=en)).
- **Safe path:** open a prefilled composer and let the user tap send. For WhatsApp, `https://wa.me/<number>?text=<urlencoded>` "does not send a message automatically" ([WhatsApp FAQ](https://faq.whatsapp.com/5913398998672934/)). For SMS, `ACTION_SENDTO` with `smsto:` and `sms_body` needs no permission ([common intents](https://developer.android.com/guide/components/intents-common)); this section did not load in this session, so **[Unverified]**.
- **Strategic option:** the **default Assistant** handler may request `READ_SMS`, `SEND_SMS` and `READ_CALL_LOG` ([Play SMS/Call Log policy](https://support.google.com/googleplay/android-developer/answer/10208820?hl=en)). Qualifying for the assistant role means implementing the system voice-assistant interfaces **[Unverified effort]**.

**Other call constraints.**
- **Invalid uses** of SMS and call-log permissions include "Call recorder", "Social graph and personality profiling", and "Remote control of user phone or other devices" ([Play SMS/Call Log policy](https://support.google.com/googleplay/android-developer/answer/10208820?hl=en)). Play also bars the Accessibility API from "remote call audio recording" ([9to5Google](https://9to5google.com/2022/04/21/google-will-block-all-third-party-call-recording-apps-on-play-store-from-may-11/)).
- **Cloud call-answering through forwarding.** DoT ordered telcos to stop USSD-based call forwarding from 15 Apr 2024 "until further notice" ([DoT order](https://dot.gov.in/sites/default/files/28032024%20ussd.pdf)). Whether that is still in force, and whether conditional-forwarding codes still work, is **[Unverified]**. It would also need a telephony provider and recording disclosures. Keep it out of the 4-day scope.
- **Recording law in India is unsettled.**
  - The Telangana HC held that secretly recording a spouse violates Article 21 ([Verdictum](https://www.verdictum.in/amp/telangana-high-court/recording-calls-without-consent-spouse-breach-privacy-article-21-1617565)).
  - A 2025 Supreme Court ruling reportedly went the other way **[Unverified]** ([Mondaq](https://webiis08.mondaq.com/india/privacy-protection/1646056/call-recordings-evidentiary-value-vs-privacy-violation)).
  - Default: always announce recording.
- **Caller ID context.** TRAI backs CNAP (verified caller name from telco KYC data) as a default feature with opt-out ([TRAI response, 28 Oct 2025](https://www.trai.gov.in/sites/default/files/2025-10/Response_CNAP_28102025_0.pdf)). Rollout deadlines in the press conflict **[Unverified]**. Our spam label should add context on top of CNAP, not compete with it.

## 5. SMS for bills and bank messages

- **`READ_SMS`** is permitted for default handlers, or under the "SMS-based money management" exception ("apps that track and manage budget"). That needs Play review, and the app "cannot share non-financial SMS history" ([Play SMS/Call Log policy](https://support.google.com/googleplay/android-developer/answer/10208820?hl=en)).
- **Android 17 OTP delay.**
  - For apps targeting API 37, standard SMS that contain an OTP "do not become available until three hours after receipt".
  - WebOTP and Retriever-format SMS are delayed for all apps.
  - Default SMS/assistant and companion apps are exempt ([Android 17 target changes](https://developer.android.com/about/versions/17/behavior-changes-17); [all apps](https://developer.android.com/about/versions/17/behavior-changes-all)).
  - Bill reminders are mostly OTP-free, but bank transaction SMS with OTPs will be delayed (inference).
- **SMS Retriever / User Consent APIs** only cover one-time verification codes ([Play policy](https://support.google.com/googleplay/android-developer/answer/10208820?hl=en)). They are useless for bill tracking.
- **Demo path:** parse SMS-app notifications through the listener (OTP content gets redacted, per §1), or let the user share an SMS's text into Sorted. Play's list of invalid uses includes "SMS or phone notification enhancement and alerts" for non-default apps ([Play policy](https://support.google.com/googleplay/android-developer/answer/10208820?hl=en)). Whether reviewers treat listener-based SMS parsing as a way around the SMS policy is **[Unverified]**: a medium risk for a Play release.

## 6. Quick commerce and cabs

| Service | Official integration | Notes |
|---|---|---|
| **Swiggy Food / Instamart / Dineout** | **Yes: Swiggy MCP (Builders Club).** 4 servers, 62 tools; OAuth 2.1 + PKCE; "production access is invite-based" ([docs](https://mcp.swiggy.com/builders/docs/start/what-is-swiggy-mcp/)) | Localhost works without approval. Redirect URIs must be "exact-match, HTTPS"; mobile clients aren't covered; the recipes mention COD ([quickstart](https://mcp.swiggy.com/builders/docs/start/developer/)). **Best route for the Instamart reorder demo.** |
| **Zepto** | None public; Zepto Café MCP was an experiment ([AIM](https://analyticsindiamag.com/ai-news-updates/zepto-cafe-now-lets-you-order-via-ai-models)) | Third-party MCPs use Zepto's private mobile API ([Apify](https://apify.com/axlymxp/zepto-mcp-server)): ToS risk. |
| **Blinkit** | None public found | The community MCP automates the website with Playwright ([Product Hunt](https://www.producthunt.com/p/blinkit-mcp)). ToS text not retrieved **[Unverified]**. |
| **Uber** | Documented deep links: `uber://?action=setPickup` with `pickup[...]`, `dropoff[...]`, `product_id` ([Uber docs](https://developer.uber.com/docs/riders/ride-requests/tutorials/deep-links/introduction)) | Opens Uber with fields filled in. The user books in Uber; on Android the destination shows only after "Set Pickup Location". |
| **Ola** | Deep links `olacabs://app/launch?` with `lat`, `lng`, `drop_lat`, `drop_lng`, `category`, `bk_act`. `utm_source` (the "XAPP token received from Ola") is mandatory ([Ola docs](https://developers.olacabs.com/docs/deep-linking)) | The booking API goes to affiliates "case-by-case" ([Ola](https://developers.olacabs.com/docs/cab-booking)). Behaviour without a token **[Unverified]**. |
| **Rapido** | No public docs found **[Unverified]** | Launch the app only. |

**Automating these apps through Accessibility** hits the Play red line in §3, and probably the services' terms as well (Blinkit/Zepto ToS **[Unverified]**).

## 7. UPI

- **Mechanism.** Build a `upi://pay` intent with `pa`, `pn`, `mc`, `tr`, `tn`, `am`, `cu` ([Google Pay India docs](https://developers.google.com/pay/india/api/android/in-app-payments)). NPCI's linking spec (the v1.6 copy) requires PSP apps to listen for UPI links, and `pa` and `pn` are mandatory ([spec copy](https://studylib.net/doc/27265723/upi.linking.specs-ver-1.6)). The newest spec is not public **[Unverified]**.
- **The PIN never touches us.** The UPI PIN is captured inside NPCI's Common Library, embedded in PSP apps, and "none of the apps can read the clear-text secret inputs" ([write-up](https://blek-website.pages.dev/blog/upi); [CL spec](https://www.github.com/librefin-in/cl-specification)).
- **Results can't be trusted on their own.** Google says to confirm with your PSP after a "Submitted" or "Succeeded" status ([Google Pay docs](https://developers.google.com/pay/india/api/android/in-app-payments)). A P2P bill payment has no PSP check, so log it as "user-reported paid".
- **No "request money" flows.** NPCI ended P2P collect requests from 1 Oct 2025 ([Business Today](https://www.businesstoday.in/personal-finance/banking/story/npci-to-tighten-upi-rules-peer-to-peer-collect-feature-to-end-in-october-489244-2025-08-13)).
- **Some UPI apps may refuse P2P intents** from non-merchant apps **[Unverified]**. Test GPay, PhonePe and Paytm on day 1. Fallback: show the VPA as a QR code to scan.

## 8. Gmail triage

- **Scope classes.** `gmail.readonly`, `metadata`, `modify` and `compose` are **Restricted**; `gmail.send` is Sensitive; `gmail.labels` is non-sensitive ([Gmail scopes](https://developers.google.com/workspace/gmail/api/auth/scopes)).
- **Security assessment.** "If you store restricted scope data on servers (or transmit), then you must go through a security assessment" ([same](https://developers.google.com/workspace/gmail/api/auth/scopes)). That is CASA: yearly, $500–$4,500, and the restricted-scope review takes about 6 weeks ([Google](https://developers.google.com/identity/protocols/oauth2/production-readiness/restricted-scope-verification); [FAQ](https://support.google.com/cloud/answer/13463817)). Unverified apps have a 100-new-user cap ([Google](https://developers.google.com/identity/protocols/oauth2/production-readiness/restricted-scope-verification)).
- **Hackathon:** run the OAuth app in Testing mode with team test accounts and keep Gmail data on the device. Testing-mode token lifetime **[Unverified]**.
- **Zero-OAuth fallback:** triage from Gmail notifications through the listener.

## 9. Smart home

- **Google Home APIs (Android).**
  - Device, Structure, Automation and Commissioning APIs for Matter and Google Home devices.
  - Public developer beta: "up to 100 users"; apps "must pass certification before launching" ([Google Developers Blog](https://developers.googleblog.com/en/build-the-future-of-home-with-google-home-apis/)).
  - GA status as of today **[Unverified]** ([Home APIs](https://developers.home.google.com/apis)).
  - Matter commissioning runs through Play services ([Commissioning API](https://developers.home.google.com/apis/android/commissioning)).
- **Android 17 local network permission.** Apps targeting API 37 must hold the runtime permission `ACCESS_LOCAL_NETWORK` (in the NEARBY_DEVICES group) to talk to LAN devices such as "smart home devices", or use system device pickers ([Android 17 target changes](https://developer.android.com/about/versions/17/behavior-changes-17)).
- **Tuya / Smart Life.** The App SDK is for building your own app ([Tuya](https://developer.tuya.com/en/smart-home-app-sdk)). For existing Smart Life devices, a Tuya cloud project can "Link Tuya App Account" with a QR scan in Smart Life ([Tuya HA guide](https://raw.githubusercontent.com/tuya/tuya-home-assistant/main/docs/platform_configuration.md)). The trial needs renewing about every 6 months ([Gladys docs](https://gladysassistant.com/docs/integrations/tuya)).
- **Indian brands.** Syska uses Tuya ([BIS Infotech](https://www.bisinfotech.com/syska-partners-with-tuya-smart-to-bring-smart-home-capabilities-in-india/)). Wipro reportedly does too (anecdotal: [HA forum](https://community.home-assistant.io/t/wipro-garnet-smart-light/127027/8)). Havells and Mi Home public APIs: **none found [Unverified]**.
- **IR.** `ConsumerIrManager`: `hasIrEmitter()`, `getCarrierFrequencies()`, `transmit(freq, pattern)`, which only sends patterns shorter than 2 seconds. It requires `FEATURE_CONSUMER_IR` ([API ref](https://developer.android.com/reference/android/hardware/ConsumerIrManager)). We need IR code tables per brand (source **[Unverified]**).

## 10. Law and privacy (India)

- **DPDP status.**
  - The DPDP Rules 2025 were notified 13 Nov 2025 (G.S.R. 846(E)) ([PwC](https://www.pwc.in/research-insights/news_alert/regulatory-insights/regulatory-insights-archives/meity-notifies-digital-personal-data-protection-rules-2025.html)); PIB says 14 Nov ([PIB](https://pib.gov.in/PressReleasePage.aspx?PRID=2190655)).
  - Rules 1, 2 and 17–21 applied immediately.
  - Rule 4 (consent managers) from 13 Nov 2026.
  - Rules 3, 5–16, 22 and 23 (notice, security, breach reporting, retention, children) from about 13 May 2027 ([YourStory](https://yourstory.com/2025/11/digital-personal-data-protection-dpdp-rules-2025-rollout-over-18-months); [eGov](https://egov.eletsonline.com/2026/11/india-s-dpdp-rules-set-registration-regime-for-consent-managers/)).
- **Consent** must be "free, specific, informed, unconditional and unambiguous with a clear affirmative action", for a specified purpose. Withdrawing it must be as easy as giving it (s.6(1), 6(4)) ([DPDPA text](https://dpdpa.com/dpdpa2023/chapter-2/section6.html)).
- **Penalties:** up to ₹250 crore for failing security safeguards; ₹200 crore for breach-notice or children's-data failures; ₹50 crore for any other breach ([Schedule](https://dpdpa.com/theschedule.html)).
- **What on-device processing means for compliance.**
  - The Act excludes "personal data processed by an individual for any personal or domestic purpose" ([s.3(c)(i)](https://dpdpa.com/dpdpa2023/chapter-1/section3.html)). That covers the user, not Sorted's company.
  - If no personal data ever leaves the phone and we never access it, our company's role as Data Fiduciary is arguably minimal. **[Unverified: legal interpretation, get counsel.]**
  - Any cloud LLM fallback, crash logs containing message text, analytics, or synced activity logs make us a processor or fiduciary. Design for this: on-device by default, per-feature consent screens, a one-tap way to revoke, and a local purge.
- **Third parties' data.** Messages and callers belong to people who never consented. Minimise retention and never upload contact graphs, which Play also bans as "social graph" use ([Play policy](https://support.google.com/googleplay/android-developer/answer/10208820?hl=en)).
- **WhatsApp.**
  - The Terms (effective 4 Jan 2021) bar "auto-messaging", automated access, and reverse engineering ([ToS](https://www.whatsapp.com/legal/terms-of-service)).
  - WhatsApp now has official **Third Party Agents** terms (updated 25 Aug 2026) for agents connected through its "3P Platform". Those chats are "not end-to-end encrypted" ([Agent Terms](https://www.whatsapp.com/legal/third-party-agents-terms)).
  - Treat that platform as the long-term compliant route for WhatsApp automation **[Unverified for consumer-side agents like ours]**.

---

## Feasibility table

| Feature | Mechanism | Hackathon demo? | Play Store release? | Risk | Notes |
|---|---|---|---|---|---|
| Read WhatsApp/SMS notifications | NotificationListenerService | Yes | Yes, with prominent disclosure | Low–Med | OTPs redacted (A15+); enable "Allow restricted settings" when sideloaded |
| Quick reply to WhatsApp | RemoteInput action, user taps Send | Likely **[test]** | Yes if user-initiated | Med | WhatsApp ToS bans auto-messaging; never send silently |
| Missed-call auto-message | CallScreening + call state → prefilled `wa.me`/`smsto:` | Yes | Yes (no `SEND_SMS`) | Low | Silent SMS needs the default handler, Assistant role or a Play exception |
| Callback reminders | Missed-call detection + local notification | Yes | Yes | Low | `READ_PHONE_STATE` + screening role |
| Spam caller labels | CallScreeningService + own notification | Yes | Yes | Low–Med | Non-contacts only; on-device list; no contact upload |
| Cloud call answering via forwarding | Carrier forwarding + telephony provider | No | Unclear | High | DoT USSD suspension; recording law; telecom rules |
| Transcribe WhatsApp voice notes | Share sheet → on-device ASR | Yes **[test Share]** | Yes | Low | Direct file access not viable (scoped storage) |
| Gmail triage | Gmail API (restricted) or Gmail notifications | Yes (Testing mode) | Needs restricted-scope verification (+CASA if server) | Med | Notification-only triage needs no OAuth |
| Blinkit/Zepto reorder | Accessibility automation | Yes (sideload) | **No** (autonomous a11y banned) | High | Use deep link/launch + user does the checkout |
| Instamart reorder | Swiggy MCP | Yes (staging/localhost) | Needs Swiggy production approval | Low–Med | Official route; check order confirmation and payment |
| Cab booking | Uber/Ola deep links | Yes | Yes | Low | User confirms in the cab app; Ola needs XAPP token |
| Bill tracking from SMS | READ_SMS (money-mgmt exception) / notifications / share | Yes | Needs Play exception | Med | Android 17 delays OTP SMS 3 h |
| UPI payment | `upi://pay` intent; user enters PIN in UPI app | Yes **[test P2P]** | Yes | Low | Never automate the UPI app; no collect requests |
| Matter / Google Home | Home APIs + Commissioning | Maybe (beta, 100 users) | Needs Google certification | Med | `ACCESS_LOCAL_NETWORK` on API 37 |
| Tuya brands (Wipro/Syska) | Tuya cloud + linked Smart Life account | Yes | Needs Tuya commercial terms **[Unverified]** | Med | Trial renewals |
| IR blaster | ConsumerIrManager | If the device has IR **[verify]** | Yes | Low | Need code tables |
| Daily brief + activity log | Local data | Yes | Yes | Low | DPDP: local storage, purge, consent per feature |

## Safe build order for the 4-day Round 2 prototype (Dec 16–20)

**Day 1, Dec 16: device truth + core plumbing.**
- On the actual iQOO 16, check SDK_INT, `hasIrEmitter()`, and the OriginOS background toggles.
- Build NotificationListenerService and an activity-log store in Room/encrypted local storage.
- Test WhatsApp RemoteInput reply, WhatsApp voice-note Share, and P2P `upi://pay` in 2–3 UPI apps.
- Write the consent and disclosure screens now; they're needed for every feature.

**Day 2, Dec 17: Calls + messaging (headline demo).**
- CallScreeningService role and missed-call detection.
- "Busy, send me a voice note" via prefilled `wa.me`/`smsto:`, sent with one tap.
- Callback reminders and spam labels from an on-device list.
- Voice-note share → on-device transcription.

**Day 3, Dec 18: Actions with approval cards.**
- Uber/Ola deep links.
- `upi://pay` bill-pay card, with SMS bills parsed from notifications or shared text.
- Swiggy MCP Instamart reorder on staging/localhost.
- IR or Tuya control of one real device.
- Every send, buy or pay goes through one-tap approval and is logged.

**Day 4, Dec 19: Daily brief + Gmail + polish.**
- Gmail (Testing mode, or notifications only).
- Daily brief.
- Optional: a sideload-only Accessibility "reorder in Blinkit" demo, labelled *experimental, not for Play*.
- Rehearse with "Disable screen share protections" on if you cast the screen.

**Dec 20: buffer, recorded backup video, submission.**

## Red lines (must not do)

1. **No silent sending.** No message, order, booking or payment goes out without a one-tap user approval (WhatsApp ToS "auto-messaging"; Play automation policy).
2. **Never touch UPI PINs, OTPs or passwords.** Don't read, store or autofill them, and don't automate UPI app screens (NPCI CL design; Android 16 `accessibilityDataSensitive`).
3. **Don't ship LLM-driven Accessibility automation on Play,** and never set `isAccessibilityTool=true` falsely (Play rejection, Play Protect block).
4. **Don't request `READ_SMS`, `SEND_SMS` or `READ_CALL_LOG`** in a Play build unless we hold the default role or have an approved exception.
5. **No call recording without announcing it,** and no accessibility-based call recording.
6. **Don't upload contacts, message bodies, call logs or Gmail content** to servers without explicit per-feature consent (DPDP s.6; Gmail CASA trigger; Play "social graph" ban).
7. **Don't scrape or reverse-engineer private APIs** (Zepto/Blinkit mobile APIs, WhatsApp). Use official routes (Swiggy MCP, deep links).
8. **Don't build P2P "collect request" flows** (NPCI ban since 1 Oct 2025).
9. **Don't use `MANAGE_EXTERNAL_STORAGE`** to grab WhatsApp media.
10. **Don't try to bypass OTP redaction** (`RECEIVE_SENSITIVE_NOTIFICATIONS` via adb) except on a private test device.

## What this means for Sorted

- **Set `targetSdk` once we read SDK_INT on the device.** If the iQOO 16 reports API 37 (Android 17), targeting 37 brings in the 3-hour OTP SMS delay and the `ACCESS_LOCAL_NETWORK` runtime permission ([Android 17 target changes](https://developer.android.com/about/versions/17/behavior-changes-17)). Plan for both rather than avoiding them.
- **Hero-flow step 6 ("Blinkit reorder runs") has no official route.** Options, in order of policy safety:
  - (a) Swiggy Instamart via the official MCP;
  - (b) open Blinkit and let the user finish checkout;
  - (c) a sideload-only Accessibility script, labelled experimental.

  Every option needs network, so the reorder step can't run in airplane mode. Show it as "drafted offline, executed on approval when online" (inference from the mechanisms above).
- **The voice-note step depends on WhatsApp's Share action.** Verify it on Day 1. If it fails, demo with a voice note shared from the Files app or recorded in Sorted.
- **Every outgoing action in the hero flow already matches the AGENTS.md approval gate.** The reply goes out through a RemoteInput or `wa.me` tap; payment through `upi://pay` with the PIN entered in the UPI app.
- **Strategic V1 question:** should Sorted register as the **default Assistant**? That is the one Play-sanctioned path to `READ_SMS`, `SEND_SMS` and `READ_CALL_LOG` without a special exception ([Play SMS/Call Log policy](https://support.google.com/googleplay/android-developer/answer/10208820?hl=en)). Effort **[Unverified]**.
