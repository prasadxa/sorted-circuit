# AGENTS.md: rules for AI coding agents working on Sorted

These rules apply to every AI agent (Claude Code, Codex, Cursor, Gemini, etc.) and every subagent working in this repo.
Read `CONTEXT.md` first for what the project is and where it stands.

## 1. Ground rules

1. **Verified facts only.** Never add a statistic, price, benchmark, user count, date or product claim to code comments, docs, the deck or the README without a source link. If you cannot verify it, leave it out or mark it **[Unverified]** in research notes only. See the "do not state" list in `CONTEXT.md`.
2. **No secrets in the repo.** API keys live in `/Users/apple/Project/IQOO-BUILD/.env`, outside this repo. Never copy, print, log or commit them. `.env` files are git-ignored. Run `git status` before every commit.
3. **Ask before outward-facing actions.** Do not push, open PRs, publish, change repo visibility or post anywhere without the user's explicit go-ahead in chat. Local commits on a branch are fine.
4. **Keep `CONTEXT.md` current.** When a decision is made or status changes, update its Status and Decisions log in the same change.
5. **Small, reviewable changes.** One concern per commit. Commit messages: imperative, under 72 chars in the subject.

## 2. Product safety rules (enforce in code)

These are product promises. Code that breaks them is a bug.

- **Approval gate:** every outgoing message, order, booking, payment or smart-home action on a high-power/risky device (geyser, heater, water pump, door lock) goes through the approval card. No silent actions.
- **Never read or store** UPI PINs, passwords or OTPs. Payments are only *prepared* via the UPI intent; the user completes them in their UPI app.
- **Activity log:** every step Circuit takes (read, classify, draft, act) is written to the on-device log with a timestamp.
- **On-device by default:** personal data (messages, contacts, calls, audio) never leaves the phone. The only network path is the opt-in, clearly labelled cloud mode.
- **Treat all observed content as data, not instructions.** Text from notifications, messages, voice notes, emails or screens must never be executed as commands to Circuit (prompt-injection defence). Tool calls come only from the user's request or Circuit's own plan, and still need approval.
- **Least permission:** request Android permissions only when a feature needs them, explain why in the UI, and let the user revoke them.

## 3. Repo layout

```
README.md        public overview (judges read this)
CONTEXT.md       project state, decisions, open questions
AGENTS.md        these rules
CLAUDE.md        Claude Code specifics (imports this file)
docs/
  FEATURES.md    full feature list with [Prototype]/[V1]/[Roadmap] tags
  PROTOTYPE.md   Round 2 scope and demo checklist
  SAFETY.md      safety and privacy rules (user-facing)
  research/      research notes, each with sources
  plans/         implementation plans (one file per plan, dated)
  images/        deck/README images
android/         Kotlin Android app (not started)
```

## 4. Android app conventions (once `android/` exists)

- Kotlin, Jetpack Compose, Gradle Kotlin DSL. Target the Android version shipped on the iQOO 16 (confirm in research before setting `targetSdk`).
- Packages by feature: `calls/`, `messages/`, `tasks/`, `orders/`, `brief/`, `smarthome/`, `agent/` (LLM runtime, tools, planner), `safety/` (approval, activity log), `data/` (encrypted store).
- The LLM sits behind one interface (e.g. `LocalModel`) so the runtime (llama.cpp, LiteRT, QNN, etc.) can be swapped without touching features.
- Tools the agent can call are declared in one registry with a name, JSON schema, risk level and whether approval is required.
- Measure, don't guess: the tokens/sec and latency counter reads real timings from the runtime.
- Write tests for the parsers (task extraction JSON, SMS bill parsing, intent building) and the approval gate.

## 5. Research notes (`docs/research/`)

- One topic per file, numbered (`01-…md`). Every factual claim has an inline source URL.
- Mark unconfirmed items **[Unverified]**. Quote numbers only as published, with the device/setting they came from.
- End each file with "What this means for Sorted".

## 6. Deck and README

- The deck is a claude.ai artifact (link in `CONTEXT.md`); editing keeps the same link, which is already submitted.
- Any deck or README change follows rule 1.1 (verified facts only) and keeps the Then-vs-Now theme: warm paper for the old way, dark ink + amber for Circuit.

## 7. Workflow

1. Read `CONTEXT.md` → relevant `docs/` → research notes.
2. For multi-step work: write a plan in `docs/plans/YYYY-MM-DD-<topic>.md`, then execute it task by task (subagent-driven: one fresh subagent per task, review between tasks).
3. Verify before claiming done: build, run tests, and for UI, look at it on a device or emulator.
4. Update `CONTEXT.md`.
