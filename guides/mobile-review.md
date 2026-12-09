# Review from a phone

This is the intended chat experience, not an implemented mobile application or verified host integration.

## Intended flow

1. Send a PR link with “Review this PR”; shared settings supply the mode and languages.
2. Receive a short digest: recommended PR action, finding counts by priority, main reasons, and material verification gaps.
3. Use short follow-ups: “details R1”, “remove R2”, “review with another agent”, or “show outgoing draft”. Vietnamese equivalents include “chi tiết R1”, “bỏ R2”, and “xem bản gửi”.
4. Inspect the exact outgoing comments and action. Say “gửi” or “post” to authorize that draft.
5. Receive the posted review link, or a clear failure/uncertainty report.

Removing a finding from a draft does not resolve a verified defect; update the recommendation honestly and distinguish omission from resolution. A request for another reviewer selects duo subject to host availability.

## Host requirements to verify

The host must provide phone-accessible chat, repository read access, access to skill files, and a private place for settings and drafts. Publishing needs GitHub review-write support; duo additionally needs an independent agent capability. Terminal use on the phone is not part of the intended flow.

Cross-device continuation requires authenticated access to the same private draft store. If unavailable, state the limitation and re-establish context before sending. Never publish private state to this public repository as a synchronization workaround. Public skill instructions alone do not implement persistence or mobile execution.

Before declaring a host supported, demonstrate reading a synthetic PR, loading settings, showing a complete draft on the phone, sending only after authorization, and safely recovering from lost connectivity. Independent review capability must be verified separately. No host has completed this acceptance exercise in this repository yet.
