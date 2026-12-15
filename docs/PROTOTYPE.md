# Round 2 prototype

Round 2: Dec 16-20, 2026. Everything below runs on the phone.

## Scope

- Hero flow live in airplane mode (below).
- Missed-call auto-message with voice-note summary.
- WhatsApp/SMS triage with reply drafts.
- On-screen tokens/sec and latency counter.

Other [Prototype] items from [FEATURES.md](FEATURES.md): smart reminders, morning brief, one-tap approval, activity log, offline badge.

## Hero flow, step by step

1. A Hindi WhatsApp voice note arrives: "kal 5 baje tak paise bhej dena, aur doodh bhi le aana".
2. The voice note is transcribed on the phone.
3. Two tasks are extracted: a payment reminder and a milk reorder.
4. A reply is drafted.
5. The user gives one-tap approval.
6. Circuit does the Blinkit reorder.
7. The result shows in the daily brief and the activity log.

## Demo checklist

- [ ] Airplane mode on (show it on screen).
- [ ] Tokens/sec and latency counter visible.
- [ ] Offline badge visible.
- [ ] Hindi voice note ready to send.
- [ ] Both tasks appear (payment reminder, milk reorder).
- [ ] Reply draft shown; approval is one tap.
- [ ] Blinkit reorder completes after approval.
- [ ] Daily brief and activity log show the result.
- [ ] Missed-call auto-message and voice-note summary shown.
- [ ] WhatsApp/SMS triage with reply drafts shown.
