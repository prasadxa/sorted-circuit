# Safety and privacy

## Approval
- Every payment, order or outgoing message needs one-tap approval.
- For UPI, the payment is prepared through the UPI app. The user approves and enters their own PIN.
- For smart-home, Circuit always asks before high-power or risky devices (geyser, heater, water pump, door lock).

## Secrets
- Circuit never sees or stores UPI PINs, passwords or OTPs.

## Transparency
- A visible activity log shows every action Circuit takes (every smart-home action is logged too).
- An offline badge shows when the agent is running fully on the phone.

## Permissions
- Circuit only reads what Android permissions allow (notifications, accessibility).
- Permissions are revocable any time. V1 adds per-app toggles and "forget this".

## Data
- The LLM runs on the phone; calls, chats and contacts never leave it.
- Memory, tasks and the activity log are kept in an encrypted on-device database.
- Cloud mode is optional, opt-in and clearly labelled.
