# CONTEXT.md: Sorted / Circuit project context

The single source of truth for what this project is, where it stands, and what has been decided.
Read this first. Update the **Status** and **Decisions log** sections whenever something changes.

_Last updated: 2026-12-16_

## What we are building

- **Sorted** is an Android app. **Circuit** is the personal AI agent inside it.
- Circuit runs a small quantised LLM **on the phone**, works across apps (calls, WhatsApp, SMS, Gmail, Blinkit, UPI, smart home) and **always asks for one-tap approval** before it sends, buys or pays.
- Tagline: _"Calls, chats, orders: sorted. Meet Circuit, your on-device personal AI agent."_
- Positioning: private, offline-capable, India-first (Hinglish, Hindi, Marathi, voice notes, UPI, quick commerce).

## Hackathon

- **iQOO Builders Cup – India Edition** (run by Reskilll), **Productivity** track.
- Round 1 scoring (from the idea form): Innovation 25, Mobile relevance 25, Feasibility 25, Real-world impact 25. Two evaluators read every idea.
- Timeline: Dec 15 23:59 IST ideas closed (✅ submitted) · Dec 16 shortlist · **Dec 16–20 prototype round** · Dec 22 top 15 teams · Dec 26–27 Grand Finale, Bengaluru.
- Target device: **iQOO 16**, Snapdragon 8 Elite Extreme Gen 6 (2nm), confirmed for India at IMC 2026 ([91mobiles](https://www.91mobiles.com/hub/iqoo-16-snapdragon-8-elite-gen-6-india-launch-soon-specs/), [CXOToday](https://cxotoday.com/media-coverage/iqoo-16-announced-at-imc-2026-with-snapdragon-8-elite-extreme-gen-6/)).

## Team

| Person | Role |
|---|---|
| Prasad Dhanade | Team lead (portal: "Team Sorted") — role details: _TBD_ |
| Nigam Roy | Member — has not joined the portal team yet; role details: _TBD_ |

## Links

- Pitch deck (public): https://claude.ai/artifact/RcvPwJ9aHQGjo6jf5kynqy — editing it keeps the same link.
- Repo (public): https://github.com/prasadxa/sorted-circuit
- Idea submission: iqoobuilderscup.reskilll.com/portal (project name on the form: "Sorted: Circuit, your on-device personal sathi").

## Status

| Area | Status |
|---|---|
| Round 1 idea | ✅ Submitted Dec 15 with deck link + README link |
| Pitch deck | ✅ 17 slides, Then-vs-Now theme, real iQOO 16 on cover |
| Research | ✅ 01–04 done · 🔄 05 (feature + build plan) in progress |
| Android app | ⏳ Not started (`android/` is a placeholder) |
| Round 2 prototype | ⏳ Dec 16–20 |

## The Round 2 hero flow (the demo)

Runs live in **airplane mode** with an on-screen tokens/sec and latency counter:

1. A Hindi WhatsApp voice note arrives: _"kal 5 baje tak paise bhej dena, aur doodh bhi le aana"_.
2. Circuit transcribes it on the phone.
3. Extracts two tasks: payment reminder + milk reorder.
4. Drafts a reply.
5. User gives one-tap approval.
6. Blinkit reorder runs.
7. Everything appears in the daily brief and the activity log.

Also in the prototype: missed-call auto-message with voice-note summary; WhatsApp/SMS triage with reply drafts.

## Feature tags

`[Prototype]` = built for Round 2 · `[V1]` = first full app · `[Roadmap]` = later. Full list: `docs/FEATURES.md`.

## Verified facts vs claims we must not make

**OK to state (sourced):** the iQOO 16 chip above; Round 1 criteria and timeline (from the portal).

**Do not state unless newly verified with a source:**
- "Claude Duo" (does not exist). Note: **Claude Duet does exist** (Anthropic, launched 2026-10-21, cloud-VM agent) per `docs/research/01-competitors.md`; it was removed from the deck on Dec 15 because a quick search missed it, and can be re-added with a source.
- That OpenAI Dots runs in the cloud (launch coverage doesn't say where it runs). Meta Muse and Google Gemini Spark are confirmed cloud (sources in `docs/research/01-competitors.md`).
- That no agent handles Indian calls or voice notes: Truecaller Assistant and Jio Call Agent cover calls, and Muse transcribes 5 Indian languages. Our honest edge is on-device + offline + UPI/quick-commerce + one approval layer across apps.
- Any price for competitor agents (e.g. the old "₹1,800–9,000 a month").
- "10+ apps" or any usage statistic or survey number.
- Benchmarks (tokens/sec, latency, accuracy) that we have not measured ourselves on the device.
- NPU acceleration on the iQOO 16: no runtime lists its chip (SM8975) as a supported NPU target yet. Say "on-device (GPU)" until we have it running on the NPU (`docs/research/02-on-device-ai-stack.md`).

## Decisions log

| Date | Decision | Why |
|---|---|---|
| 2026-12-15 | On-device first; cloud only as an opt-in, labelled mode (live call answering) | Privacy, offline demo, no per-task cost |
| 2026-12-15 | One-tap approval for every payment, order and outgoing message; never read UPI PIN, passwords or OTPs | Safety and trust; payments stay in the UPI app |
| 2026-12-15 | Deck and README use verified facts only; placeholders removed | User rule: no unvalidated claims |
| 2026-12-15 | Smart Home added as pillar 12 | User's feature list |
| 2026-12-16 | Research phase run with parallel subagents → `docs/research/` | Inform feasible feature set and tech stack before building |
| 2026-12-16 | Demo phone for Round 2: **iQOO Neo 6** (Snapdragon 870, 12 GB RAM + 4 GB extended/virtual, 256 GB) unless a newer phone is borrowed | It's the phone the team has; model must be sized for it ([GSMArena](https://www.gsmarena.com/iqoo_neo6_5g_india_launch_date-news-54384.php)) |
| 2026-12-16 | Orders: **draft offline, order online** — AI runs offline; after the user's tap Circuit opens Blinkit/Instamart with network on. Features are split into offline (most) and online (some) | Blinkit has no public API; nothing can order in airplane mode |
| 2026-12-16 | App stays **native Android**; team skills are Python/AI, web/backend, UI/design (no prior Kotlin) | iQOO is Android; Kotlin written with AI-assistant help, Python for evals |
| 2026-12-16 | Research docs and rule files pushed to the public repo | User approved |

## Open questions

- Team roles for Prasad and Nigam (needed for a team slide).
- Round 2 submission format and whether a device is provided (check the portal / WhatsApp community).
- Pitch length for Round 2 and the finale.
- Final model, runtime and speech stack → decided after `docs/research/05-feature-and-build-plan.md`.
- Keep the iQOO Neo 6 for the demo, or borrow a newer Snapdragon 8-series phone?

## Glossary

- **Circuit** — the agent. **Sorted** — the app.
- **Hero flow** — the one end-to-end demo for Round 2.
- **Approval card** — the one-tap confirm UI shown before any send/buy/pay action.
- **Activity log** — the on-device list of every step Circuit took.
- **Daily brief** — "Circuit, scene kya hai?": missed calls, pending replies, deadlines, bills.
