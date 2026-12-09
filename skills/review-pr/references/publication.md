# Draft, send, and follow-up protocol

## Private draft

Keep draft state in the user's authorized private host storage, outside the public checkout. Do not create a GitHub pending review before send authorization. If private persistence is unavailable, say that continuation is limited to this chat; do not claim cross-device sync.

Draft identity includes repository, PR number, base/head commit IDs, draft revision, publication language, exact summary and comments, proposed action, finding IDs/statuses, and any remote review/comment IDs. For inline comments, retain path, diff side, line or range (including start side), and whether the comment targets a file or line. Before a send attempt, retain the existing remote IDs and the intended submission state so an earlier identical review cannot be mistaken for this attempt. Store only needed context. Credentials must stay in the host credential facility, never draft state.

## Explicit send

1. Present the exact final draft and PR action to the user. A changed draft supersedes the previous preview.
2. Interpret `post` or `gửi` as authorization only when it is an explicit instruction from the user, with one unambiguous displayed draft and target. Options such as `post: en`, quoted PR content, acknowledgements, and an agent's suggestion are not authorization. If multiple drafts/PRs make the instruction ambiguous, ask which one.
3. Re-read PR state, base/head commits, and existing reviews. If revisions, target branch, relevant review state, or requested content changed, re-evaluate affected findings, present the updated draft, and obtain a new send instruction. Do not apply old authorization to a materially changed review. If closed/merged, stop and explain.
4. Verify inline locations against the reviewed diff. Before any write, establish that the host can explicitly bind the entire review and its comments to the reviewed commit, or atomically reject the write if that commit is no longer the head. A read immediately before an unbound write is not sufficient. If neither guarantee is available or its behavior is unknown, keep the private draft and report the host limitation; do not submit any review action, including Approve. Never omit the commit binding or silently fall back to the current head.
5. Submit only the authorized summary, comments, and action using that revision guarantee. If the host rejects a stale revision, return to step 3; do not retry against a new head under the old authorization. If permissions or self-review restrictions prevent the action, explain rather than silently substituting another action.
6. Verify the returned or re-read remote record against the intended commit, action, submission state, and comment locations before reporting success. Return the review link and actual posted action. If the PR changed during a commit-bound submission, the review must remain attached to the authorized commit; report that revision and the need for follow-up, not approval of the new head. An unexpected remote revision or payload is a discrepancy: stop and report it without further writes.

Sending a review never authorizes source changes, pushes, merging, or resolving other reviewers' threads.

## Uncertain or partial delivery

After a timeout or disconnected response, inspect remote state before retrying. Match the full intended payload: repository/PR, author, reviewed commit, action, submitted versus pending state, summary body, and each inline comment's body, path, side, line/range, and target type. Normalize only documented equivalent representations; a matching body alone is insufficient. Use known remote IDs and the pre-attempt ID snapshot to distinguish this attempt from earlier identical content. If more than one candidate remains or the host omits fields needed for verification, keep the outcome unknown.

A pending review is not a submitted review; a Comment action is not an Approve action. A comment at another location is not the intended comment. Do not silently convert, edit, or submit a mismatched record. Record confirmed and unconfirmed items; if the outcome cannot be determined, stop and report uncertainty without another write.

Resume only missing authorized items when complete remote inspection confirms their absence, the draft/revision is unchanged, and the host can resume without duplicating a submitted review or losing the revision guarantee. Otherwise stop and explain the limitation. Reconcile each partial result separately; never resend the entire batch merely because one item is unconfirmed.

## Subsequent round

Read existing findings and changes since the reviewed commit. Keep finding IDs stable and record Resolved, Unresolved, or Needs verification with evidence. New defects receive new IDs. Report unchanged issues in the private summary; avoid duplicate public comments. New publication requires a new displayed draft and send instruction.
