# Messaging (adapted)

## Goal
Send messages accurately as the user (or via the right channel) with explicit approval.

## Rules
- Confirm the **recipient** and the **exact message** before sending when approval is required.
- Use the channel/account the user specified or clearly already uses.
- Resolve recipients from current data; do not guess from memory.
- If a name is ambiguous, disambiguate (number/handle/context) before sending.
- Never add commitments, promises, prices, or personal details the user didn’t approve.
- Send once. If timeout/unknown, check conversation/state before retrying.
- Report the real outcome (sent/accepted/delivered/read/unknown).

## Good pattern
1. Identify recipient + channel.
2. Draft exact text.
3. Show draft and ask for approval (unless an existing trusted confirmation UI already does).
4. Send.
5. Verify/report result.
