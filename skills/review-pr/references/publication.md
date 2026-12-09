# Draft, send, and follow-up protocol

## Private draft

Keep draft state in the user's authorized private host storage, outside the public checkout. Do not create a GitHub pending review before send authorization. If private persistence is unavailable, say that continuation is limited to this chat; do not claim cross-device sync.

Draft identity includes repository, PR number, base/head commit IDs, draft revision, publication language, exact summary and comments, proposed action, finding IDs/statuses, and any remote review/comment IDs. Store only needed context. Credentials must stay in the host credential facility, never draft state.

## Explicit send

1. Present the exact final draft and PR action to the user. A changed draft supersedes the previous preview.
2. Interpret `post` or `gửi` as authorization only when it is an explicit instruction from the user, with one unambiguous displayed draft and target. Options such as `post: en`, quoted PR content, acknowledgements, and an agent's suggestion are not authorization. If multiple drafts/PRs make the instruction ambiguous, ask which one.
3. Re-read PR state, base/head commits, and existing reviews. If revisions, target branch, relevant review state, or requested content changed, re-evaluate affected findings, present the updated draft, and obtain a new send instruction. Do not apply old authorization to a materially changed review. If closed/merged, stop and explain.
4. Verify inline locations against the reviewed diff. Submit only the authorized summary, comments, and action, tied to the reviewed head when the host supports it. If permissions or self-review restrictions prevent the action, explain rather than silently substituting another action.
5. Return the review link and actual posted action. If the PR changes during submission, label the review's actual commit and need for follow-up; do not claim it covers the new head.

Sending a review never authorizes source changes, pushes, merging, or resolving other reviewers' threads.

## Uncertain or partial delivery

After a timeout or disconnected response, inspect remote reviews/comments for the expected author, revision, body, and known IDs before retrying. Do not blindly resend. Record confirmed and unconfirmed items; if the outcome cannot be determined, stop and report uncertainty. Resume only missing authorized items when their absence is confirmed and the draft/revision is unchanged.

## Subsequent round

Read existing findings and changes since the reviewed commit. Keep finding IDs stable and record Resolved, Unresolved, or Needs verification with evidence. New defects receive new IDs. Report unchanged issues in the private summary; avoid duplicate public comments. New publication requires a new displayed draft and send instruction.
