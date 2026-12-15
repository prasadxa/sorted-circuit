# 06 — How AI agents operate apps in real time, and how Sorted's Circuit can do it on Android

Researched 2026-12-16. Method: web search plus fetching official docs, engineering blogs, arXiv abstracts and Hugging Face model cards (licences read from the HF API that day). Every factual claim has an inline source. **[Unverified]** means it was not confirmed from a primary source in this session. "Inference" means our own reasoning. Numbers appear only where a source publishes them; any arithmetic of ours is labelled as such. This note builds on [01](01-competitors.md) (products), [03](03-android-integrations-and-policy.md) (Android/Play), [04](04-research-papers.md) (GUI-agent papers) and [05](05-feature-and-build-plan.md) (build plan), and does not repeat them.

## TL;DR

- **None of the big consumer agents drives a third-party Android app from an ordinary Play app.** OpenAI Dots, Claude Duet, Meta Muse, Grok Bot and Gemini Spark run on **cloud VMs with their own browser plus API connectors**. The only production agent that taps through Android apps is **Gemini screen automation**. It runs in an "on-device virtual phone environment" on a short list of devices ([Google](https://support.google.com/gemini/answer/16940971)) and is built on a privileged OS framework (Android **Computer Control**) that only **OEM-preloaded assistants** can use ([Android Developers](https://developer.android.com/ai/computer-control)).
- **Android's official agent routes are closed to a normal third-party app today.**
  - Calling *other* apps' **AppFunctions** needs `EXECUTE_APP_FUNCTIONS`, "which Android grants only to authorized system assistants" ([AppFunctions](https://developer.android.com/ai/appfunctions)).
  - **Computer Control** needs the privileged `ACCESS_COMPUTER_CONTROL` permission ([Computer Control](https://developer.android.com/ai/computer-control)).
  - Play forbids using the Accessibility API to "autonomously initiate, plan, and execute actions" ([Play policy](https://support.google.com/googleplay/android-developer/answer/10964491?hl=en)).
- **The only route a third-party app has to an LLM agent that taps through arbitrary apps is AccessibilityService.** It is fine for a **sideloaded** Round 2 demo but **not shippable on Play**. For launch, the options are: API-first actions (intents, deep links, MCP) on Play; a separate sideload "Labs" build; or a **vivo/iQOO partnership** (preload plus Computer Control).
- **Best-practice loop.** Observe with the accessibility tree plus an optional Set-of-Mark screenshot. Plan online with Claude. Act on the device. **Verify every step on the device.** Stop at a one-tap approval before anything irreversible. Learn as you go through **semantic app notes and parameterised, self-repairing skills**, not recorded macros. Small on-device GUI models are not reliable enough to act alone. Our Neo 6 (Android 14) also cannot use any Android 16+ agent API.

---

## 1. How the big agents actually operate apps

| Agent | Where it acts | How it perceives and acts | Published loop, verification, safety | Latency |
|---|---|---|---|---|
| **OpenAI CUA / Operator / ChatGPT agent** | Hosted "virtual computer" ([MIT AI Agent Index](https://aiagentindex.mit.edu/2025/chatgpt-agent)) | **Screenshots / raw pixels** with a virtual mouse and keyboard. "Screenshots from the computer are added to the model's context"; the model reasons with chain of thought, then clicks, scrolls or types ([OpenAI CUA](https://openai.com/index/computer-using-agent/)) | Self-corrects; "seeks user confirmation for sensitive actions, such as entering login details or responding to CAPTCHA"; trained to confirm "before finalizing tasks with external side effects"; "Watch mode" on sensitive sites; a monitor model pauses on suspicious content (same page). Published success: OSWorld 38.1%, WebArena 58.1%, WebVoyager 87% (same page, Jan 2025) | Not published |
| **OpenAI Dots** | Each Dot has its own isolated cloud VM and browser, plus ChatGPT's connectors/plugins (secondary sources: [Tom's Guide](https://www.tomsguide.com/ai/openai-gave-chatgpt-a-virtual-computer-to-run-errands-for-you), [Paralect](https://www.paralect.com/stack/dots)) **[Unverified at primary]** | Browser plus connectors. A Nov 2026 APK teardown shows ChatGPT for Android gaining call/SMS/screen-reading permissions and a "Dot card", but nothing has shipped ([Android Authority](https://androidauthority.com/chatgpt-android-call-text-view-screen-3740765)) | Proactive research mode reportedly cannot send or control a browser (secondary) | Not published |
| **Claude Duet** | "A cloud-based computer, or your own if you allow it"; the browser runs in "its own dedicated virtual machine in the cloud" ([Anthropic](https://claude.com/resources/articles/claude-duet-safety-privacy-and-security)) | Connected apps plus a browser driven by "a fixed set of commands"; browser content comes back as "page text, screenshots, and downloads" (same) | Before sensitive actions it shows "the action, the destination, and the content, including every recipient". A **separate intent-check classifier** (built on Claude Code's auto-mode classifier) checks "whether the action matches your intent". Passwords go through an encrypted sign-in form; tokens are injected by a proxy. One-time Link cards. The user can take over the cloud browser, and Claude does not see the page while they do (same) | Not published |
| **Claude computer-use tool (API)** | Your VM/container (client-side tool) | Screenshot + `left_click`/`type`/`scroll`/`zoom`/`key`/`wait`; 17 actions in `computer_toolset_20260801` (Haiku 5.5, Sonnet 5.5, Opus 5.5 …) ([docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool.md)) | Loop until no tool calls; stop the batch on error. Docs recommend asking Claude to screenshot after each step to verify; human confirmation for consequential actions; classifiers scan screenshots for injection (same) | Docs: latency "might be too slow compared with regular human-directed computer actions" (same). Screenshot ≈ 1,000–1,800 tokens; keep the last 3 screenshots ([Anthropic best practices, May 2026](https://claude.com/blog/best-practices-for-computer-and-browser-use-with-claude)) |
| **Claude on Android (today)** | The user's phone | **Intents and the share sheet only**: drafts open in WhatsApp/SMS pre-filled; the user sends ([Claude Help](https://support.claude.com/en/articles/11869629-using-claude-with-android-apps)). Claude's computer use is Mac-only ([9to5Google](https://9to5google.com/2026/03/24/claude-can-now-remotely-control-your-computer-and-it-looks-absolutely-wild-video/)) | The user reviews in the destination app (same) | — |
| **Gemini screen automation (Android)** | The **user's phone**, "on-device virtual phone environment" ([Google](https://support.google.com/gemini/answer/16940971)). Press says the virtual screen is processed in the cloud ([9to5Google](https://9to5google.com/2026/02/25/gemini-automation-android/)) **[Unverified at primary]** | Screenshots of a virtual display + injected taps/swipes/text via **Computer Control** ([Android Developers](https://developer.android.com/ai/computer-control)) | Per-app Always / Ask / Don't allow. Asks before sending messages or changing addresses. **The user taps the final order/ride button themselves**; the user takes control for payment, sign-in, account creation. "Take control" / "Stop task" in a live notification. Google warns about prompt injection. Languages: English, Japanese, Korean, Spanish. Countries include **India**. Devices: Pixel 10/11, Galaxy S26/Z8, Motorola Signature 27 only ([Google](https://support.google.com/gemini/answer/16940971)) | Not published |
| **Gemini Spark** | Cloud VMs; can also use the user's desktop Chrome ([Google Help](https://support.google.com/gemini/answer/17094507)) | Workspace APIs + MCP + remote or local browser; Android "Halo" is only a status layer ([TechCrunch](https://techcrunch.com/2026/05/19/google-introduces-gemini-spark-a-24-7-agentic-assistant-with-gmail-integration/)). Whether Spark uses screen automation on Android: **[Unverified]** | The user takes over the browser for sign-in and payment (same Help page) | Not published |
| **Gemini Computer Use model / built-in tool** | Developer's environment | Request + screenshot + recent action history → one UI-action function call, repeated ([Google, Oct 2025](https://blog.google/technology/google-deepmind/gemini-computer-use-model/)). Mobile actions such as `open_app`, `long_press_at`, `go_home` on Vertex ([Vertex docs](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/computer-use)); a developer demo drives an emulator over ADB with normalised 0–999 coordinates ([Phil Schmid](https://www.philschmid.de/gemini-android-computer-use)) | An out-of-model **per-step safety service** checks each proposed action; confirmation for high-stakes actions ([Google](https://blog.google/technology/google-deepmind/gemini-computer-use-model/)). Gemini 3.5 Flash can auto-stop on detected injection ([Android Authority](https://www.androidauthority.com/gemini-3-5-flash-computer-use-model-3681381/)) | Only a chart description: "70%+ accuracy, ∼225 sec latency" per task (2.5 model, Browserbase harness) ([Google](https://blog.google/technology/google-deepmind/gemini-computer-use-model/)) |
| **Project Astra** | User's phone (demo) | I/O 2025 demo recorded the screen and sent taps/swipes; footage suggested it was slow ([Android Authority](https://www.androidauthority.com/project-astra-android-ai-agent-3559266)) | — | Not published |
| **Meta Muse** | "Muse Secure VM, a dedicated secure computer with its own browser"; a Sentinel agent must approve anything sent to the internet ([Meta](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/)) | Browser + connected apps; WhatsApp is a **chat surface**, not something Muse operates (same) | Checks before email/purchase; Link one-time cards (same) | Not published |
| **xAI Grok Bot** | "Bots have their own computer … in the cloud" ([xAI](https://grok.com/news/introducing-grok-bot)) | Works on platforms "with no clean API or MCP" (i.e. GUI); mechanism not described (same) | Comes back "when something needs your approval" (same) | Not published |

**Patterns to copy:**
1. Agents prefer APIs, connectors and MCP, and use the GUI as a fallback. Google even **excludes apps that have Connected Apps (AppFunctions) from screen automation** ([Google](https://support.google.com/gemini/answer/16940971)).
2. Every published design keeps **the final purchase or payment tap with the human**, or uses one-time cards.
3. Duet and Gemini both use a **separate, out-of-model checker** on each action.
4. **User takeover** is a first-class control.
5. No vendor publishes per-step latency for its consumer agent.

**A warning from China.** ByteDance's Doubao phone assistant (ZTE nubia, Dec 2025) drove apps using the system-level `INJECT_EVENTS` permission. WeChat, Taobao and Alipay then blocked it or flagged "security risk", and Doubao stopped operating WeChat ([Yicai](https://www.yicaiglobal.com/news/wechat-some-chinese-banking-apps-reportedly-restrict-devices-with-bytedances-new-ai-voice-assistant), [Sixth Tone](https://www.sixthtone.com/news/1019137)). Target apps can and do fight GUI agents, even OEM-blessed ones. Whether Indian apps (WhatsApp, Blinkit, UPI apps) detect accessibility automation is **[Unverified]**.

---

## 2. Android-native routes for agents (as of Dec 2026)

| Route | What it gives | Who can use it | On a vivo/iQOO phone |
|---|---|---|---|
| **AppFunctions** (`androidx.appfunctions`, Android 16+) | Apps expose typed functions, "the mobile equivalent of tools within MCP"; caller uses `AppFunctionManager` ([docs](https://developer.android.com/ai/appfunctions)) | **Exposing** functions: any app. **Calling other apps**: "requires the privileged `EXECUTE_APP_FUNCTIONS` permission, which Android grants only to authorized system assistants" (same). The reference page lists it as "Protection level: normal" with "allowlist checks … enforced at runtime" ([Manifest.permission](https://developer.android.com/reference/android/Manifest.permission#EXECUTE_APP_FUNCTIONS)). Either way, an allowlist decides. Gemini access goes through the Connected Apps developer preview (same docs). Play AppFunctions policy from **2027-04-14** ([Play](https://support.google.com/googleplay/android-developer/answer/16585319)) | Sorted can **expose** its own functions (e.g. `createTask`) on Android 16+ so Gemini or Jovi could call Sorted. Sorted **cannot call** Blinkit's. Blinkit/Zepto/WhatsApp AppFunctions availability **[Unverified]**. Neo 6 is on Android 14 ([iQOO community](https://community.iqoo.com/in/thread/99043)), so none of this works there |
| **Computer Control** (Android 17, preview) | Assistant launches up to **6 target apps** in a "secure background virtual display", captures screen content, injects taps/swipes/text, hands control to the user for transactions; system consent dialog ([docs](https://developer.android.com/ai/computer-control)). Built on Virtual Device Manager; consent "for a single session or for all future sessions" ([Android Authority](https://www.androidauthority.com/android-computer-control-feature-3603862/)) | "OEM-preloaded" assistants with privileged `ACCESS_COMPUTER_CONTROL` only (docs). The Android 17 CDD requires a consent UI for App Functions and Computer Control ([CDD](https://source.android.com/docs/compatibility/17/android-17-cdd)) | Only via a **vivo/iQOO preload partnership**. vivo's own Jovi agent in OriginOS 7 (Android 17) mostly calls vivo's own "atomic capabilities"; third-party reach is early ([Huxiu via search](https://www.huxiu.com/article/4892711.html), [ifeng](https://tech.ifeng.com/c/8wc2wZxXNM4)) **[Unverified detail]** |
| **"Automation" permission page** (Android 17) | Users pick, per assistant and per app, "Always allow / Only this time / Don't allow"; covers "direct app functions" and "screen automation" ([Google Help](https://support.google.com/android/answer/18921033?hl=en)) | Gemini and "other qualified AI assistants" (same). What "qualified" means for third parties: **[Unverified]** | OriginOS may put it at a different settings path (same page) |
| **Assistant role** (`ROLE_ASSISTANT`, `VoiceInteractionService`) | On invocation: the `AssistStructure` view hierarchy and a screenshot of the current screen ([VoiceInteractionSession](https://developer.android.com/reference/android/service/voice/VoiceInteractionSession)). Future Android "C" requires `READ_ASSIST_STRUCTURE_SCREEN_CONTENT` (normal) to get screen content ([Manifest.permission](https://developer.android.com/reference/android/Manifest.permission)). `EXECUTE_APP_ACTION` (`internal\|role`) "is only granted to the Assistant application selected by the user" (same); what it unlocks is **[Unverified]** | Any app the user picks as default assistant (ChatGPT already can be ([Android Authority](https://androidauthority.com/chatgpt-android-call-text-view-screen-3740765))). Also unlocks the SMS/Call-log exception ([03](03-android-integrations-and-policy.md)) | Yes. This gives **context, not actuation**: one snapshot per invocation, no taps |
| **App Actions / shortcuts.xml** | Built-in intents that Gemini or Assistant match to open an app screen ([docs](https://developer.android.com/guide/app-actions/intents)) | Matched by Google's assistant, not by third parties | Not useful for Sorted as a caller |
| **Intents / deep links / share** | `wa.me`, `upi://pay`, Uber/Ola links, `ACTION_SEND` (see [03](03-android-integrations-and-policy.md), [05](05-feature-and-build-plan.md)) | Anyone | Yes. This is Claude's own Android pattern ([Claude Help](https://support.claude.com/en/articles/11869629-using-claude-with-android-apps)) |
| **MCP** | Swiggy Food/Instamart/Dineout MCP for ChatGPT, Claude and Gemini ([Swiggy](https://www.swiggy.com/corporate/press-release/swiggy-now-lets-you-order-food-dineout-and-shop-on-instamart-directly-inside-chatgpt-and-claude/)); production access by invite ([Swiggy docs](https://mcp.swiggy.com/builders/docs/start/what-is-swiggy-mcp/)). Official Kotlin SDK has HTTP client transports ([kotlin-sdk](https://raw.githubusercontent.com/modelcontextprotocol/kotlin-sdk/main/README.md)). Zomato/Zepto MCP claims conflict; Blinkit none found ([Inc42](https://inc42.com/buzz/how-swiggy-is-using-ai-agents-to-take-commerce-beyond-its-app/)) **[Unverified]** | Anyone with access | Yes, best via our FastAPI relay (OAuth redirect rules in [05](05-feature-and-build-plan.md)) |
| **MediaProjection** | Full-screen or single-app capture; consent "before each media projection session"; the status-bar chip lets the user stop it ([docs](https://developer.android.com/media/grow/media-projection)). Android 15 hides OTP notifications and credential screens from screen sharing ([Google Security Blog](https://security.googleblog.com/2024/05/io-2024-whats-new-in-android-security.html)) | Anyone | Pixels only; **cannot tap**. Only useful if we avoid accessibility screenshots |
| **AccessibilityService** | Node tree, `ACTION_CLICK`/`SET_TEXT`, `dispatchGesture`, `performGlobalAction(BACK/HOME)`, `takeScreenshot` (fails with `ERROR_TAKE_SCREENSHOT_SECURE_WINDOW` on `FLAG_SECURE` windows), `disableSelf()` ([AccessibilityService](https://developer.android.com/reference/android/accessibilityservice/AccessibilityService)) | Anyone technically. Play bans LLM-planned use (§6). Android 16 `accessibilityDataSensitive` hides flagged views (e.g. payment flows) from non-accessibility-tool services ([View](https://developer.android.com/reference/android/view/View), [blog](https://developer.android.com/blog/posts/enhancing-android-security-stop-malware-from-snooping-on-your-app-data)). Android 17 **Advanced Protection** blocks activating non-accessibility-tool services ([heise](https://heise.de/-11210703), [Malwarebytes](https://www.malwarebytes.com/blog/mobile/2026/03/google-cracks-down-on-android-apps-abusing-accessibility)). Sideloaded apps need "Allow restricted settings" ([03](03-android-integrations-and-policy.md)) | Works on OriginOS/Funtouch when sideloaded. OEM background killing of a11y services **[Unverified]** ([03](03-android-integrations-and-policy.md)) |

**Neo 6 reality (inference from the sources above).** On Android 14 we have accessibility, MediaProjection, the Assistant role, intents and MCP. We have no AppFunctions, no Computer Control, no Android 17 automation page and no `accessibilityDataSensitive`. Payment screens may therefore still be readable on the Neo 6. **We should still treat them as off-limits.**

---

## 3. Best architecture for a real-time GUI agent on Android

### 3.1 Observation
- **Primary: the accessibility tree.** It is cheap, private-friendly and precise. Prune it to visible, interactive or labelled leaf nodes: `id`, class, text, content-desc, `isPassword`, bounds, and the clickable/editable/scrollable flags.
- **Add a Set-of-Mark screenshot only when needed.** Google's AndroidWorld reference agent M3A feeds "a list of UI elements derived from the Android accessibility tree's leaf nodes", the raw screenshot and a SoM screenshot "with numeric labels … for each UI element", then acts "by referencing the specific mark" ([AndroidWorld](https://arxiv.org/html/2405.14573)).
- **The two inputs complement each other.** In that paper's table, Gemini 1.5 Pro M3A scored **19.4%** with the a11y tree only and **22.8%** with SoM (screen + tree) on AndroidWorld, but lower on MobileMiniWoB++ (57.4 vs 40.3) (same). Neither input wins everywhere, so use both adaptively.
- **When to take a screenshot (inference).** Only when the tree is poor (custom-drawn Blinkit tiles, images without labels, WebViews) or the verifier is unsure.
- **Screenshot source.** `AccessibilityService.takeScreenshot` (API 30+, rate-limited: `ERROR_TAKE_SCREENSHOT_INTERVAL_TIME_SHORT`) or MediaProjection. Both are blank or refused on `FLAG_SECURE` screens (docs above). That refusal is itself a **sensitive-screen signal**.

### 3.2 Action space (typed function calls, not free text)
`tap(mark)`, `long_press(mark)`, `type(mark, text, submit?)`, `scroll(mark|screen, dir)`, `back()`, `home()`, `launch(package)`, `open_uri(uri)`, `wait(ms)`, `ask_user(question)`, `request_approval(card)`, `done(summary)`, `fail(reason)`.

- **Execute by node.** Use `ACTION_CLICK`/`ACTION_SET_TEXT`; fall back to coordinate gestures via `dispatchGesture` only when needed.
- **Precedent.** This mirrors the Gemini mobile tool (`open_app`, `click`, `type`, `press_key`, `long_press_at`, `go_home`) ([Phil Schmid](https://www.philschmid.de/gemini-android-computer-use), [Vertex](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/computer-use)). MAI-UI's action space also adds **user engagement** and **MCP tool calls** next to UI actions ([MAI-UI](https://arxiv.org/abs/2512.22047)).
- **Why we cannot reuse Claude's computer tool (inference).** Our gateway is OpenAI-compatible, so the native `computer_toolset` probably isn't exposed **[Unverified]**. We declare these as ordinary function tools instead.

### 3.3 Planner, executor, verifier
1. **Planner (online LLM).** Turns the request into sub-goals with **success predicates** ("cart shows 'Amul Taaza 1L' qty 1"). It also chooses the route: API, deep link or GUI.
2. **Actor (online LLM, cheaper model).** Given the current pruned tree/SoM, the sub-goal and a short history, it outputs **one** action. Mobile-Agent-v2/E and M3A all separate planning from acting and add reflection ([04](04-research-papers.md)). M3A writes a post-action summary using "before-and-after UI states" ([AndroidWorld](https://arxiv.org/html/2405.14573)).
3. **Executor (on device, deterministic).** Checks that the target package is allowed, that the mark exists and the action is allowed. Performs the action, then waits for the UI to settle (window-content-changed events plus a timeout).
4. **Verifier (on device first).** Diffs the tree, checks the predicate by string or regex on node text, and confirms the expected package is in the foreground. It escalates to an LLM check only if ambiguous. Anthropic's docs say to explicitly verify after each step rather than act "as if its actions succeeded" ([docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool.md)).
5. **Recovery ladder (inference).**
   - Dismiss a known pop-up (from memory).
   - Then `back()`, then re-plan from the current screen.
   - Then relaunch the app.
   - Then `ask_user`. InquireMobile found most agents almost never ask for help ([04](04-research-papers.md)).
   - **Hard cap** on steps and on repeated identical screens.

### 3.4 API-first, GUI-fallback
**The router order is:**
1. Sorted-internal tools.
2. MCP via the relay (Swiggy Instamart).
3. Deep link or intent with pre-filled data (`wa.me/?text=`, `upi://pay`, Uber/Ola).
4. GUI agent, only for what is left (Blinkit "reorder", replying inside a specific WhatsApp chat).

Google applies the same order: apps with Connected Apps are excluded from screen automation ([Google](https://support.google.com/gemini/answer/16940971)), and Android's automation page lists "direct app functions" before "screen automation" ([Google Help](https://support.google.com/android/answer/18921033?hl=en)). APIs are faster, auditable and immune to layout changes (inference).

### 3.5 "Learning as it goes" without saved commands

| | Brittle saved macro (what we must NOT build) | Learned app knowledge (what the papers do) |
|---|---|---|
| Content | Fixed sequence of taps/coordinates recorded once | Semantic notes about screens and elements ("search box: id `search_bar`, label 'Search for atta, dal…'"), page-transition graphs, **parameterised** sub-task plans |
| Who decides each step | The script | The LLM, every run. Memory is a *hint* in the prompt |
| On UI change | Breaks silently | The verifier detects the mismatch; the agent re-plans and **rewrites the note** |
| Transfer | None | Templates reused across apps and tasks |

Evidence:
- **AppAgent** writes per-app element docs by exploration or by watching a demo ([04](04-research-papers.md)).
- **AutoDroid** builds a UI transition graph into "task knowledge"; **MobileGPT** stores sub-tasks as a page graph (82.7% on new tasks, 98.75% adapting) ([04](04-research-papers.md)).
- **AppAgentX** evolves shortcuts from its own history: no-memory baseline 16.9% → 70.8% with chain memory ([arXiv 2503.02268](https://arxiv.org/html/2503.02268v3)).
- **MobiMem** uses Profile, Experience (multi-level templates) and Action memory. It reports up to 50.3% higher success and "up to 9x" lower end-to-end latency on mobile, with no retraining ([arXiv 2512.15784](https://arxiv.org/abs/2512.15784)).
- **EvoSkill-GUI** keeps skills as multi-file packages with backup localisation and failure-recovery rules. A reflect-revise-reuse loop edits them; it reports +6.0% on AndroidWorld and +16.2% on MobileWorld ([arXiv 2609.17653](https://arxiv.org/abs/2609.17653)).
- **UI-Mem** abstracts successful trajectories into templates "across different applications" ([arXiv 2602.05832](https://arxiv.org/abs/2602.05832)).

**For Circuit (inference):**
- Store **per-app notes** and **skill templates** on the device (SQLCipher), keyed by package, app version and screen signature.
- The first run on an unseen app explores live with the online planner. Afterwards a "summariser" call writes notes from the verified trajectory.
- Later runs retrieve the notes, so they need fewer LLM calls (and need vision less often).
- None of this is a user-visible "saved command". It never runs without the planner, and the verifier checks every step.
- **Caveat:** on Play this is still LLM-driven accessibility (§6).

### 3.6 Grounding and GUI models

| Model | Sizes | Licence (HF API, 2026-12-16) | Published mobile results |
|---|---|---|---|
| UI-TARS-1.5 | 7B released | Apache-2.0 ([HF](https://huggingface.co/ByteDance-Seed/UI-TARS-1.5-7B)) | UI-TARS-2 73.3 AndroidWorld ([04](04-research-papers.md)); UI-TARS-2 weights released? **[Unverified]** |
| GUI-Owl-1.5 | 2B/4B/8B/32B (Instruct, Thinking) | MIT ([HF](https://huggingface.co/mPLUG/GUI-Owl-1.5-2B-Instruct)) | AndroidWorld 2B 67.9, 4B 69.8, 8B-Thinking 71.6; "edge deployment" claim (model card) |
| MAI-UI (Alibaba Tongyi) | 2B/8B/32B/235B-A22B | Apache-2.0 ([HF](https://huggingface.co/Tongyi-MAI/MAI-UI-2B)) | 76.7% AndroidWorld (best variant; per-size figures in report). **Device–cloud collaboration**: local agent, cloud called on deviation, gated on data sensitivity; "+33% on-device performance, >40% fewer cloud calls" ([arXiv 2512.22047](https://arxiv.org/abs/2512.22047)) |
| UI-Venus-1.5 (Ant) | 2B/8B/30B-A3B | Apache-2.0 ([HF](https://huggingface.co/inclusionAI/UI-Venus-1.5-2B)) | 30B-A3B: 77.6 AndroidWorld; "40+ Chinese mobile apps" (model card) |
| Holo2 (H Company) | 4B/8B/30B-A3B | 4B Apache-2.0 ([HF](https://huggingface.co/Hcompany/Holo2-4B)) | 4B 64.6, 30B-A3B 71.6 AndroidWorld (model card) |
| AutoGLM-Phone-9B (Zhipu) | 9B (+Multilingual) | MIT ([HF](https://huggingface.co/zai-org/AutoGLM-Phone-9B)) | Chinese-app focus; the framework drives phones over ADB with sensitive-action confirmation and takeover ([GitHub](https://github.com/zai-org/Open-AutoGLM)) |
| OS-Atlas | 4B/7B | Apache-2.0 ([HF](https://huggingface.co/OS-Copilot/OS-Atlas-Base-4B)) | Grounding ([04](04-research-papers.md)) |
| ShowUI | 2B | HF card says MIT ([HF](https://huggingface.co/showlab/ShowUI-2B)); 04 lists Apache-2.0, so check the repo | Grounding |
| Ferret-UI Lite (Apple) | 3B | **[Unverified]** | 28.0% AndroidWorld ([04](04-research-papers.md)) |
| Gemma 4 E2B (our offline LLM) | 2.3B eff. | Apache-2.0 | Image input with "screen and UI understanding … and pointing" ([HF](https://huggingface.co/google/gemma-4-E2B-it)); **no published AndroidWorld score** |

**On-phone feasibility.** No published GUI-model numbers exist for a Snapdragon 870.
- The nearest data point is PastForward on a Galaxy S26 Ultra: a mean action step of 2.62 s prefill + 5.95 s decode + 2.52 s UI settle, and a median VLM time of 8.34 s ([arXiv 2609.32166](https://arxiv.org/pdf/2609.32166); figures from the PDF via search snippet; the abstract confirms only "1.63–2.36×" speedups) **[partly Unverified]**.
- AutoDroid-V2 reports 46.3 s of LLM time per task vs 669.2 s for a step-wise baseline on a Snapdragon 8 Gen 2 ([arXiv 2412.18116](https://arxiv.org/pdf/2412.18116); snippet) **[partly Unverified]**.
- DroidPrefill cuts per-step latency by up to 85% on NPUs ([arXiv 2611.20772](https://arxiv.org/abs/2611.20772)).

**Conclusion (inference).** On a three-generations-older, CPU-only Neo 6 ([05](05-feature-and-build-plan.md)), a 2–4B GUI VLM per step is not demo-viable. **Run GUI reasoning online.** If we want an open grounding model, host it on the relay GPU (GUI-Owl-1.5-4B, MAI-UI-2B/8B or UI-Venus-1.5-2B are permissive). On the phone, Gemma E2B handles only text-only decisions over the pruned tree for known skills.

---

## 4. Hybrid split for Sorted

| On device (offline-capable) | Online (via FastAPI relay → Claude) |
|---|---|
| STT, intent parse, route choice (API vs GUI), slot filling (Gemma 4 E2B) | **Planner** for new apps/screens and re-plans (Sonnet 5.5) |
| Tree capture and pruning; screen signature; memory retrieval | **Actor** per step (Haiku 5.5 first; escalate to Sonnet on failure). Vision only when the tree is insufficient |
| **Sensitive-screen detector** and **redaction** before any upload | Optional hosted open grounding model (GUI-Owl/MAI-UI) |
| Executor, verifier rules, recovery ladder, step caps | Note/skill summariser after a verified run |
| Risk classifier → **ApprovalGate** (never delegated to the cloud) | — |
| Kill switch, takeover, ActivityLog | — |

MAI-UI's device–cloud split (local monitor, cloud on deviation, sensitivity-gated) is the published precedent ([arXiv 2512.22047](https://arxiv.org/abs/2512.22047)). **Offline mode** keeps API/intent routes, plus GUI replay of **already-learned** skills with E2B choosing from tree text, verified by rules. Exploration of unseen apps needs online mode (inference, given Ferret-UI Lite's 28.0% and M3A-on-Gemma-2's 9.5% AndroidWorld ([AndroidWorld](https://arxiv.org/html/2405.14573))).

**Published cost inputs (Claude API list prices; our gateway's prices may differ, [Unverified]):**
- **Prices** ([pricing](https://platform.claude.com/docs/en/about-claude/pricing)):
  - Haiku 5.5: $0.10 / MTok input, $0.50 / MTok output (prompts ≤100k).
  - Sonnet 5.5: $2 / MTok input, $10 / MTok output; cache hits at 0.05×.
  - Tool-use system prompt: 286 tokens on both models.
- **Image tokens** = ⌈w/28⌉ × ⌈h/28⌉ ([computer-use docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool.md)). Anthropic's own figure is "roughly 1,000–1,800 input tokens" per screenshot ([best practices](https://claude.com/blog/best-practices-for-computer-and-browser-use-with-claude)).
  - *Our arithmetic:* a 1080×2400 phone screen downscaled to 540×1200 = 20 × 43 = **860 tokens** (≈ $0.000086 on Haiku 5.5, ≈ $0.0017 on Sonnet 5.5).
  - At 720×1600 = 26 × 58 = **1,508 tokens** (≈ $0.00015 / ≈ $0.0030).
- **Not measured yet:** tree-text tokens, output tokens, steps per task and round-trip latency. **Measure these on the Neo 6 over Indian mobile data; quote nothing else.** The tool-definition overhead of Anthropic's native computer toolset (~4,500 tokens) doesn't apply to our own small function set, but cache the stable prefix anyway (same pricing page).

**Keeping personal data minimal (design; GUIGuard is the research basis):**
- **Text over pixels.** Send the pruned tree text, not the screenshot, by default. Never send notifications or status bar (crop to the app window).
- **On-device masking before upload.**
  - Mask `isPassword` nodes, and nodes in phone-number, amount, UPI-ID and OTP patterns.
  - Mask chat-list contact names except the target contact.
  - Replace them with typed placeholders (`<CONTACT_2>`, `<AMOUNT_1>`) that the device maps back at execution time.
- **Never-upload list.** UPI and banking packages, any `FLAG_SECURE` window, and screens matching "UPI PIN / OTP / CVV / card number".
- **Why rule-based on the device.** GUIGuard proposes exactly this three-stage split (on-device recognition → sanitising → remote agent on protected screenshots). It also reports that current VLMs, including Claude, are unreliable at *localising* private content ([arXiv 2601.18842](https://arxiv.org/abs/2601.18842)). So do the masking with on-device rules, not by asking the cloud model.
- **Relay hygiene.** No image logging on the relay. Anthropic notes computer-use data is ZDR-eligible on its API ([docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool.md)); whether our gateway retains requests is **[Unverified]**.

---

## 5. Safety

1. **Confirmation gates.**
   - Classify each proposed action *on the device* (not by the planner) as read / reversible / **irreversible** (send, buy, pay, delete, call, change address).
   - Irreversible actions pause on an approval card that shows **action, destination, full content and every recipient**, the same fields Duet shows ([Anthropic](https://claude.com/resources/articles/claude-duet-safety-privacy-and-security)).
   - Values that came from screen or message content get provenance flags ([05](05-feature-and-build-plan.md)).
   - For checkout and UPI, copy Gemini: **stop before the final button and let the user tap it** ([Google](https://support.google.com/gemini/answer/16940971)).
2. **Out-of-model action checker.** A separate call or rule set asks: "does this action match the user's original request?" It sees only the user request and the typed action, not the screen. Gemini runs a per-step safety service ([Google](https://blog.google/technology/google-deepmind/gemini-computer-use-model/)) and Duet runs an intent classifier, and Anthropic admits page text can sway it, so it is "one safeguard among several" ([Anthropic](https://claude.com/resources/articles/claude-duet-safety-privacy-and-security)).
3. **Sensitive-screen detection.**
   - Signals: `FLAG_SECURE` (screenshot error), `isPassword` nodes, a package on the denylist, OTP/PIN keywords in Hindi and English.
   - On Android 16+, `accessibilityDataSensitive` views simply vanish from our tree ([View](https://developer.android.com/reference/android/view/View)); treat a sudden empty tree inside a checkout as sensitive.
   - Action: hand off to the user, never type.
4. **Prompt injection from screen content.**
   - Screen text is **data**: datamarked, never a source of tools or recipients (CaMeL/Spotlighting, [04](04-research-papers.md)).
   - Mobile attacks reach up to 93% success ([04](04-research-papers.md)), and Google warns that hidden instructions can make its own agent order, change addresses or send messages ([Google](https://support.google.com/gemini/answer/16940971)).
   - Mitigations: a per-task **package allowlist** (inference), abort on unexpected dialogs, and an AgentDojo-style regression suite.
5. **Kill switch.** Combine three paths:
   - A floating Stop button (accessibility overlay).
   - A hardware-key shortcut (`FLAG_REQUEST_FILTER_KEY_EVENTS` delivers key events "before applications" ([AccessibilityServiceInfo](https://developer.android.com/reference/android/accessibilityservice/AccessibilityServiceInfo))).
   - A "Stop" action in the ongoing notification.
   - All three cancel the loop. `disableSelf()` turns the service off entirely ([AccessibilityService](https://developer.android.com/reference/android/accessibilityservice/AccessibilityService)).
6. **User takeover.** Pause as soon as the user touches the screen (a11y touch-interaction events; exact behaviour **[Unverified]** on OriginOS), and resume only on an explicit "Continue". Unlike Computer Control's virtual display, accessibility acts on the **real foreground screen**, so the phone is unusable while Circuit drives (inference). Keep tasks short and visible.

---

## 6. Play Store reality for launch

**Current policy text** ([Play Accessibility policy](https://support.google.com/googleplay/android-developer/answer/10964491?hl=en)):
- "Any use of the Accessibility API that enables an app to autonomously initiate, plan, and execute actions or decisions is strictly prohibited."
- "This does not prohibit deterministic, rule-based automation, where behavior follows a static, human-defined script."
- "A general assistant that is voice-activated … would not qualify as an accessibility tool"; "automation tools, assistants" are named as non-accessibility tools.
- Only verified `isAccessibilityTool` apps whose core purpose is disability access are exempt.

The sensitive-permissions page adds that the API "cannot be requested for … an app that autonomously initiates, plans, and executes actions or decisions" and must not "power autonomous decision-making agents" ([Play](https://support.google.com/googleplay/android-developer/answer/16585319)). The 2026-10-29 policy announcement covers agentic purchases under the Payments policy, but its text was not retrievable ([Play](https://support.google.com/googleplay/android-developer/answer/18100766)) **[Unverified]**.

**So a Play-distributed app cannot ship an LLM that taps through other apps via accessibility.** That is exactly Circuit's GUI mode. (Our own "learned skills" are still LLM-planned, so they don't fall under the "static, human-defined script" carve-out; inference.)

**Compliant designs for the Play build:**
1. **API-first actions.** Intents, deep links and share with pre-filled content; the user taps Send/Pay in the target app (Claude's own Android pattern ([Claude Help](https://support.claude.com/en/articles/11869629-using-claude-with-android-apps))). MCP through the relay (Swiggy). UPI via `upi://pay`.
2. **Default Assistant role.** Read the current screen's `AssistStructure` and screenshot *when the user invokes Circuit* ("reply to this chat", "add this to cart list"). Context only; the action then goes through route 1.
3. **Expose AppFunctions** from Sorted on Android 16+, so Gemini, Jovi or other system assistants can call Sorted's tasks and reminders. Gemini needs Connected Apps enrolment ([docs](https://developer.android.com/ai/appfunctions)).
4. **"Guided mode" overlay.** Circuit highlights the next element and the user taps it. Whether this still needs an accessibility declaration, and whether Play would approve it, is **[Unverified]**. Treat it as a policy question to put to Play support, not an assumption.

**Needs sideload or an OEM:**
- **Full autonomous GUI agent (Round 2 demo).** Sideloaded APK; user enables "Allow restricted settings" ([03](03-android-integrations-and-policy.md)). Android developer verification is not yet enforced in India, global rollout in 2027 ([03](03-android-integrations-and-policy.md)).
- **vivo/iQOO partnership.** Preload Circuit as a privileged/OEM assistant to get `ACCESS_COMPUTER_CONTROL`: virtual-display automation, system consent, the user keeps using the phone ([Computer Control](https://developer.android.com/ai/computer-control)). Possibly allowlisting for `EXECUTE_APP_FUNCTIONS` too. Whether vivo grants third parties these on OriginOS 7 is **[Unverified]**; it is a business-development question.

---

## Recommended design for Sorted

### Round 2 (Dec 16–20, sideloaded, Neo 6 / Android 14)
1. **Router:** intents / `wa.me` / `upi://pay` / Uber-Ola links first; **GUI agent only for Blinkit reorder and an in-chat WhatsApp reply** (two apps on the allowlist).
2. **GUI agent:**
   - AccessibilityService observes a pruned tree. Take a SoM screenshot only if the tree lacks labels, and only after on-device masking.
   - Claude via the relay: Sonnet 5.5 plans, Haiku 5.5 acts per step.
   - On-device executor, verifier and recovery ladder; step cap of about 25 (our own bound).
3. **Learning demo:**
   - Run 1 explores Blinkit live and writes app notes from the verified trajectory.
   - Run 2 retrieves them and needs fewer LLM calls. **Show the step count on screen.** This demonstrates "learns as it goes" without any saved command.
4. **Approval:** one-tap card before "Send" in WhatsApp. For Blinkit, stop at the cart/checkout and hand off; the user taps Pay.
5. **Kill switch and takeover visible on stage.** ActivityLog shows every observation and action.
6. **Offline:** API-first routes only, plus a read-only explanation of what it *would* do. GUI exploration is labelled "online".
7. **Honest labels:** "Sideloaded research build; the Play version uses deep links and approved APIs."

### Launch (Play, iQOO 16 / Android 17)
- **Play APK:** API-first router, MCP integrations, Assistant-role context, Sorted's own AppFunctions, and guided mode if Play confirms it. **No LLM-driven accessibility.**
- **"Circuit Labs":** an opt-in sideload build with the full GUI agent, with extra disclosure. Pursue a **vivo/iQOO preload with Computer Control** as the real path to "Gemini-style" automation.
- **Keep the agent core OS-agnostic.** Planner, actor, verifier and memory sit behind a `ScreenDriver` interface: `AccessibilityDriver` (Labs), `ComputerControlDriver` (OEM), `GuidedDriver` (Play).

### Agent loop

```mermaid
flowchart TD
    U[User speaks Hindi/English] --> STT[On-device STT + Gemma E2B intent]
    STT --> R{Router}
    R -->|API/MCP/intent exists| API[Call tool / fire intent with prefilled data]
    R -->|no API| MEM[Retrieve app notes and skills on device]
    MEM --> OBS[Observe: pruned a11y tree, SoM screenshot only if needed]
    OBS --> SENS{Sensitive screen? FLAG_SECURE, PIN/OTP, denylist}
    SENS -->|yes| HAND[Hand off to user]
    SENS -->|no| RED[On-device redaction and placeholders]
    RED --> PLAN[Online planner Sonnet / actor Haiku: one typed action]
    PLAN --> CHK[On-device risk classifier + intent checker]
    CHK -->|irreversible| APPR[One-tap approval card]
    APPR -->|denied| STOP[Stop and log]
    APPR -->|approved| EXE
    CHK -->|safe| EXE[Executor: node action / gesture / back / launch]
    API --> APPR2[Approval if send/buy/pay] --> DONE
    EXE --> VER{Verifier: predicate met? expected package?}
    VER -->|progress| GOAL{Goal reached?}
    VER -->|mismatch| REC[Recovery: dismiss popup, back, replan, ask user] --> OBS
    GOAL -->|no| OBS
    GOAL -->|yes| LEARN[Summarise verified trajectory into notes/skills]
    LEARN --> DONE[Done, log, speak result]
    KILL[Kill switch / user touch] -.-> STOP
```

## Risks

- **Policy:** the Play ban on autonomous accessibility agents is explicit and was restated in 2026 ([Play](https://support.google.com/googleplay/android-developer/answer/10964491?hl=en)). Advanced Protection blocks such services on Android 17 ([heise](https://heise.de/-11210703)).
- **Target-app resistance:** apps may detect automation and log the user out or block payments (Doubao precedent ([Yicai](https://www.yicaiglobal.com/news/wechat-taobao-honor-of-kings-among-151-apps-to-reject-doubao-phone-assistant))). WhatsApp's terms prohibit "auto-messaging" ([03](03-android-integrations-and-policy.md)).
- **Reliability:** the best published AndroidWorld scores are in the 70s ([MAI-UI](https://arxiv.org/abs/2512.22047), [UI-Venus](https://huggingface.co/inclusionAI/UI-Venus-1.5-2B)), on benchmark apps, not Blinkit. Expect failures; the demo needs a rehearsed path plus graceful hand-off.
- **Latency:** step latency is unpublished for the cloud agents. On-device VLM steps are around 8 s even on a flagship (PastForward, partly unverified). A live loop over Indian 4G is unmeasured.
- **Privacy/DPDP:** screenshots of chats are personal data. Redaction quality is unproven (GUIGuard).
- **Injection:** screen and notification content can hijack agents ([04](04-research-papers.md)).
- **Device:** Neo 6 has no Android 16+ protections, so it is *more* permissive than launch phones. A demo that works there may not work on the iQOO 16 (inference).
- **Gateway:** OpenAI-compatible relays may not expose Anthropic's computer toolset, image limits or ZDR terms. **[Unverified]**

## Open questions for the user

1. Are we comfortable shipping Round 2 as a **sideloaded** build with the GUI agent, and telling judges plainly that the Play build is API-first?
2. Should we open talks with **vivo/iQOO** (hackathon sponsor) about preload and `ACCESS_COMPUTER_CONTROL` / AppFunctions allowlisting on OriginOS 7?
3. Which two GUI tasks are the demo? (Proposed: Blinkit reorder up to the cart; WhatsApp in-chat reply.) Is Blinkit reachable at all on the venue network/account?
4. Does our gateway pass images and function-calling for Haiku/Sonnet 5.5? At what price, and does it retain request bodies?
5. Do we host an open grounding model (GUI-Owl-1.5-4B / MAI-UI-2B) on the relay, or rely on Claude alone?
6. What is the step cap and per-task cost ceiling? Who sees the ActivityLog?
7. Should Sorted expose AppFunctions now, so Gemini and Jovi can call Circuit on Android 16+ phones?
8. Should we ask Play policy support, in writing, whether "guided mode" (overlay hints, the user taps) is acceptable?

## What this means for Sorted

- **The "operates apps like Dots/Duet/Spark" requirement can be met only in the sideload `demo` flavour (or via an OEM deal), not in the Play `prod` flavour.** The `prod` flavour gets the API-first router, MCP, the Assistant role, its own AppFunctions and (if Play agrees) guided mode. The `demo` flavour gets the full accessibility GUI agent ([Play policy](https://support.google.com/googleplay/android-developer/answer/10964491?hl=en)). Build the agent core once, behind a `ScreenDriver` interface.
- **Online mode (CallMissed relay → Claude Haiku/Sonnet 5.5) does the GUI reasoning; offline mode does intents, known skills and safety.** No published evidence supports a phone-run GUI VLM on a Snapdragon 870 (§3.6).
- **"Learning in real time" = app notes plus self-repairing, parameterised skills written from verified runs.** The LLM still plans every run, so these are not saved commands (§3.5). The demo should show run 2 using fewer steps than run 1.
- **Safety is on the device and separate from the planner:**
  - a risk classifier and intent checker;
  - the approval card (action, destination, content, recipients);
  - stopping before the final pay button;
  - a sensitive-screen hand-off;
  - redaction before any upload;
  - a visible kill switch and takeover.
- **Architecture doc inputs:** `Router`, `ScreenDriver` (Accessibility / ComputerControl / Guided), `Observer` (tree pruner + SoM), `Redactor`, `Planner`, `Actor`, `Executor`, `Verifier`, `AppMemory` (notes, skills), `RiskClassifier`, `ApprovalGate`, `KillSwitch`, `ActivityLog`.
