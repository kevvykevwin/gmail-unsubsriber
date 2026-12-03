# State machines in gmail-unscriber

Source snapshot: current primary checkout, branch `main`, HEAD `3a35c04e5e4394cb0df4bf375781b35acb34a112`, reviewed 2026-11-27. Rechecked against `origin/main` on 2026-12-03; the undo description follows that source.

This document makes the reviewed lifecycle behavior explicit without changing runtime code. Named conceptual states below describe control flow where no persisted enum exists. This is static source analysis, not runtime or external-service verification.

## Unsubscribe fallback

The machine is implicit in ordered early returns in [UnsubscribeHandler](../src/gmail_unsub/unsubscribe/handler.py#L47). Its states describe an attempt, not confirmation that a sender will stop future mail.

```text
selected → one_click → mailto → browser → spam → result
                success at any attempted method → record history → return
```

| Stage | Eligibility | Success | Failure or absence |
|---|---|---|---|
| One-click | Supports one-click and has URL | Record result and return | Continue to mailto |
| Mailto | Has mailto link | Record result and return | Continue to browser |
| Browser | URL exists and skip_browser is false | Record result and return | Continue to spam |
| Spam | skip_spam is false | Record spam result and return | Record failed spam result and return |
| Exhausted | All eligible methods unsuccessful and spam skipped | — | Record NOT_POSSIBLE / FAILED |

Intermediate failed methods are not individually recorded by the orchestrator; it records the terminal result. Handler exceptions escaping their own implementations can interrupt the chain because this method does not wrap all calls in a general catch. Batch execution is sequential and skips browser by default.

## Spam undo

[undo_spam](../src/gmail_unsub/unsubscribe/handler.py#L153) searches history in the order returned by storage for a spam action with message IDs, calls remove_from_spam and returns a boolean. Missing IDs/history or a removal exception returns false. This reverses spam marking only; it does not reverse an HTTP or email unsubscribe. The method does not rewrite historical success as an undone state.

## OAuth credential lifecycle

[GmailAuthenticator](../src/gmail_unsub/auth/oauth.py#L25) separates missing, load_failed, valid, refreshable and reauthorization_required credentials. Missing/invalid unrefreshable credentials start the local OAuth flow. Expired credentials with a refresh token try refresh; failure falls back to OAuth. Successfully refreshed or newly authorized credentials are saved with owner-only file permissions. A malformed/unreadable existing token raises AuthenticationError rather than silently starting over.

`is_authenticated` accepts valid or potentially refreshable credentials without testing refresh against Google. `revoke` deletes the local token file; it does not call Google's remote revocation endpoint. Local absence and remotely revoked access must not be conflated.

## Scope

Reviewed unsubscribe orchestration, batch and undo. Scan aggregation and browser-page internals are not exhaustively modeled. No email, browser or Gmail mutation was performed for this documentation.

