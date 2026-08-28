---
description: Show live Steel browser sessions and release the ones no longer in use
---

Audit the Steel browser sessions this credential is holding open. Sessions bill
while they run and each one occupies a concurrency slot.

1. Call `steel_session_diagnostics` with no session id to rediscover the live
   handles for this credential. It starts no new browser.
2. List what is open: session id, what it was last doing, and how long it has
   been idle.
3. Release every session that is not part of work still in progress in this
   conversation, using `steel_session_release`. If a session is mid-task, say so
   and leave it alone.
4. Report what you released and what you kept. If nothing was open, say so — that
   is the healthy state, not an error.
