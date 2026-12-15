![Sorted: Circuit](docs/images/cover.jpg)

# Sorted

**Calls, chats, orders: sorted. Meet Circuit, your on-device personal AI agent.**

Built for the **iQOO Builders Cup – India Edition**, **Productivity track**.

**Team:** Prasad Dhanade, Nigam Roy

**Pitch deck:** https://claude.ai/artifact/RcvPwJ9aHQGjo6jf5kynqy (the link may need sharing before it opens)

## How Sorted meets the Round 1 criteria

**Innovation.** Sorted is an on-device, cross-app agent built around calls, WhatsApp voice notes, Hinglish, UPI and Blinkit, rather than a general-purpose cloud assistant.

**Mobile relevance.** Circuit runs on the iQOO 16's Snapdragon 8 Elite Extreme Gen 6. It uses the phone's voice, notifications, accessibility and IR blaster, and works in airplane mode.

**Feasibility.** It uses small 3-4B, 4-bit open models and standard Android APIs. Round 2 is a narrow hero flow. Cloud is opt-in and only for live calls.

**Real-world impact.** It is made for students, professionals, small shops and families. It is private, with no per-task cloud cost.

## Timeline

- Dec 16: shortlist
- Dec 16-20: prototype round
- Dec 22: top 15 teams
- Dec 26-27: Grand Finale in Bengaluru

## Problem

Every day, Indians handle missed calls, WhatsApp floods, Hindi and Marathi voice notes, emails, bills and repeat orders spread across many apps. Important tasks get buried, and nothing ties them together.

Cloud personal agents (for example OpenAI Dots, Meta Muse, Google Gemini Spark) run on cloud servers, so chats, contacts and calls must be sent to the cloud. They are also general-purpose, not built around calls, WhatsApp voice notes, Hinglish, UPI and Blinkit.

## Solution

Sorted is a personal AI agent app. Circuit is the agent inside it. Like a trusted right-hand, it quietly handles the small stuff. A small quantised LLM runs locally on the iQOO 16, so it works across apps without sending personal data to the cloud.

## Then vs Now

| | The old way | The Circuit way |
|---|---|---|
| Picture | ![Old way](docs/images/old-way.jpg) | ![Circuit way](docs/images/new_way.jpg) |
| Calls, chats, orders | Spread across many apps, handled by hand | Triaged in one place, with a draft ready for approval |
| Important tasks | Buried in chats and voice notes | Extracted as tasks and reminders |
| Personal data | Sent to cloud servers by cloud agents | Stays on the phone |

## Hero demo flow

Runs live in airplane mode:

1. A Hindi WhatsApp voice note arrives: "kal 5 baje tak paise bhej dena, aur doodh bhi le aana".
2. It is transcribed on the phone.
3. Two tasks are extracted: a payment reminder and a milk reorder.
4. A reply is drafted.
5. One-tap approval.
6. Blinkit reorder.
7. It shows in the daily brief and the activity log.

Details: [docs/PROTOTYPE.md](docs/PROTOTYPE.md)

## Feature overview

Legend: **[Prototype]** built for Round 2, **[V1]** first full app, **[Roadmap]** later. Full list in [docs/FEATURES.md](docs/FEATURES.md).

| # | Area | Highlights |
|---|---|---|
| 1 | Calls | Missed-call auto-message and voice-note summary task [Prototype]; callback reminders, post-call notes, spam labelling [V1]; live AI call answering, opt-in cloud [Roadmap] |
| 2 | Messages and voice notes | WhatsApp/SMS triage, Hindi/Marathi/English voice-note transcription, reply drafts after approval [Prototype]; group digest, Gmail, translation [V1]; scheduled messages [Roadmap] |
| 3 | Tasks | Task and deadline extraction, smart reminders [Prototype]; promise tracker, calendar events, college mode [V1] |
| 4 | Money and bills | Bill tracking, UPI prepared via the UPI app, spending summary [V1]; split-bill reminders [Roadmap] |
| 5 | Orders and errands | Blinkit reorder with approval [Prototype]; usual items, Zepto/Swiggy/Instamart, cabs, delivery and train tracking [V1]; recharge reminders [Roadmap] |
| 6 | Daily brief and voice | Morning brief [Prototype]; Hinglish voice control, evening wrap-up [V1]; driving mode [Roadmap] |
| 7 | Personal memory and search | On-device memory, search, screen help [V1]; camera/screenshot reading [Roadmap] |
| 8 | Focus | Focus mode auto-replies, notification batching [V1] |
| 9 | Privacy, safety and control | One-tap approval, activity log, offline badge [Prototype]; permission toggles, encrypted storage, privacy dashboard [V1] |
| 10 | Family and accessibility | Elder mode, family shared reminders [Roadmap] |
| 11 | Business mode (premium) | WhatsApp order capture, dues reminders, call handling, multi-number, CRM sync [Roadmap] |
| 12 | Smart home | Hinglish voice control, Matter/Wi-Fi devices, Indian smart-home apps, IR remote, routines [V1]; some reminders and summaries [Roadmap] |

![Smart home: Indian switchboard and AC at night](docs/images/smart_home.jpg)

## Why on-device, why iQOO 16

- **Privacy:** calls, chats and contacts never leave the phone.
- **Works offline:** the full demo runs in airplane mode.
- **Chip:** the Indian iQOO 16 uses the Snapdragon 8 Elite Extreme Gen 6 (2nm), confirmed at IMC 2026. Sources: [91mobiles](https://www.91mobiles.com/hub/iqoo-16-snapdragon-8-elite-gen-6-india-launch-soon-specs/), [CXOToday](https://cxotoday.com/media-coverage/iqoo-16-announced-at-imc-2026-with-snapdragon-8-elite-extreme-gen-6/).
- **No cloud bill per task.**
- **Works across** WhatsApp, SMS, Gmail and shopping apps.

## Safety

- Every payment, order or outgoing message needs one-tap approval.
- Circuit never sees or stores UPI PINs, passwords or OTPs.
- A visible activity log shows what Circuit did.
- It only reads what Android permissions allow (notifications, accessibility), revocable any time.

Details: [docs/SAFETY.md](docs/SAFETY.md)

## Languages

English, Hindi, Marathi, voice and text, including mixed Hindi-English.

## Tech stack

- On-device LLM: small open model (Llama, Gemma or Qwen class, about 3-4B), 4-bit quantised, on NPU/GPU.
- On-device speech-to-text for Indian languages and on-device text-to-speech.
- Android app in Kotlin with a Notification Listener (read messages, reply via notification quick-reply) and an Accessibility Service (app actions).
- Encrypted on-device database for memory, tasks and the activity log.
- Optional, opt-in, clearly labelled cloud mode: Python/FastAPI backend for heavy tasks and live call answering via call forwarding.

## Architecture

```mermaid
flowchart LR
    A[Notification Listener / Accessibility Service] --> B[On-device STT]
    B --> C[On-device LLM]
    C --> D[Task / reply / action]
    D --> E[One-tap approval]
    E --> F[App action]
    C <--> G[(Encrypted local DB)]
    C -.-> H[Optional opt-in cloud mode]
    H -.-> C
```

The dashed path is the optional, opt-in cloud mode. Everything else runs on the phone.

## Prototype scope

Round 2 prototype: hero flow live in airplane mode, a missed-call auto-message with voice-note summary, WhatsApp/SMS triage with reply drafts, and an on-screen tokens/sec and latency counter. See [docs/PROTOTYPE.md](docs/PROTOTYPE.md).

## Roadmap

1. **Prototype:** Round 2 scope above.
2. **V1:** first full app (features tagged [V1]).
3. **Roadmap:** later features (tagged [Roadmap]), including Business mode and the opt-in cloud mode.

## Business model

- Free core on-device agent.
- Premium for small businesses: WhatsApp order capture, dues reminders, automatic call handling, CRM sync, multi-number.
- Possible OEM partnership to ship Circuit built-in on iQOO/vivo phones.

## Status

Round 2 prototype in progress, Dec 16-20, 2026.

## Repo layout (planned)

```
android/   Kotlin app
docs/      Documentation (FEATURES, PROTOTYPE, SAFETY, images)
```
