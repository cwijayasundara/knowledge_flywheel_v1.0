# Daybreak review (commit 7408a32, read-only, nothing executed)
Verdict: a strong agent, approval and app layer with no knowledge layer beneath it yet.

**Status, 18 Dec 2026:** fixed and released in [9fc7cb5](https://github.com/cwijayasundara/daybreak_v1.0/commit/9fc7cb541f5cc2fdc877392a4b68364abd48590f), except real single sign-on, which is not built. The findings below describe the older commit 7408a32; update any copy that still runs it.

## Issues confirmed directly in source (backend/src/daybreak unless noted)
1. HIGH. Shared apps run on the platform origin with the viewer's cookie. web/src/App.tsx:223,365 uses sandbox="allow-scripts allow-same-origin"; server.py APP_CSP allows connect-src 'self'; current_user reads the daybreak_user cookie. App JavaScript could therefore call platform APIs (approve, publish, share) as whoever views it. Fix: separate origin and scoped app tokens.
2. HIGH. Wake-up events are lost if a run fails. lanterns.py claims events and acknowledges watches before agent_run; the timeout and exception paths only mark the run as error. Fix: release or retry claimed events on failure.
3. HIGH. Review evidence can be laundered. lantern_agent.py EVIDENCE_EXCLUDE omits read_file and subagent task output, so text the model wrote can return as evidence.
4. HIGH. The message reviewer never sees the recipient's dataset groups. common_groups is computed at message_review.py:39 and never used in the context.
5. MEDIUM. Webhook payloads are inserted without escaping, so a closing </untrusted_webhook_payload> tag in the body ends the fence (lanterns.py).
6. MEDIUM. finish_run slices JSON at 200,000 characters and runs() later parses it, so an oversized log breaks run history.

## Reported by the code reader, later confirmed and fixed in 9fc7cb5
Optional recipe-gate header; judge sees only the first 20,000 characters of a file; runs stuck in "running" after a crash; unaudited /api/data reads; Slack token passed to every recipe subprocess. Sign-in was an unsigned username cookie, labelled development-only; it is now a random, expiring session token, but the sign-in itself is still a password-free picker for local use.

## Block mapping
Strong: agent runtime, approvals, apps and inbox. Partial: connectors (seeded SQLite, real Slack reader), metrics query layer, decision records, agent memory, skills catalogue, tool access, evaluation gates, audit. Absent: landing store, parsing, extraction, identity resolution, validation of facts, ontology registry, assertion ledger, knowledge graph, text index, curator agent (described in reports only).
