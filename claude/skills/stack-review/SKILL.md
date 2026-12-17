---
name: stack-review
description: "Review a stacked PR whose slice branches were merged into the final branch: skip what the slice reviews covered, and review integration points, telemetry, security, and QA across the stack."
effort: xhigh
disallowed-tools: Edit, Write, NotebookEdit
---

Target: `$ARGUMENTS`, the final PR (number or URL; empty means the current branch's PR), optionally followed by the numbers of the stack's other PRs. PR only: a local diff has no review history, so point me to `/my-review`.

The slices were reviewed one at a time; the final PR shows them all at once. Re-reviewing it repeats those reviews and buries what no one has seen. These limits are the point:
- Code a slice review covered is closed: raise nothing about its line-level correctness, style, or naming, except through the four areas below or as a security or data-loss problem.
- Raise a finding only if it survives `my-review/references/importance-filter.md` at `strict`, Scope gate included.
- No `review-orchestrator`, research subagents, or lens fan-out. One `rg` or LSP pass per seam.
- Never check out the branch (`my-review/SKILL.md` Step 1 constraints). It posts only the review and issue comments.

**Map the stack.** For the final PR F, read `gh pr view` and `gh api repos/{owner}/{repo}/pulls/{F}/commits --paginate` (capped at 250 commits; say so if hit). The stack's other PRs are the ones in `$ARGUMENTS`; else merged PRs whose base is F's head branch, repeated for each one's head branch (`gh pr list --state merged --base <branch> --json number,headRefName,headRefOid,mergeCommit`); plus any `#N` in F's commit headlines. Show me the map and how you found each PR. Never guess at a PR nothing links.

**Split reviewed from unreviewed.** Slices are usually squash merged: each lands as one new commit, so its branch SHAs never appear downstream. A commit belongs to another stack PR when it is that PR's `mergeCommit`, else when its headline names `#N` or its SHA is in that PR's commits (`gh api .../pulls/{n}/commits`). What remains in a PR's range is its own. Judge each PR's range separately: a slice squashed into a slice appears in F only inside the outer squash. A stack PR's reviewed head is the `commit_id` of its latest approving review, else its latest submitted review (`gh api .../pulls/{n}/reviews`). Unreviewed, so review in full (correctness included) at the strict bar:
1. A stack PR's own commits after its reviewed head (`gh api .../compare/{reviewed}...{headRefOid}`, less commits another stack PR owns). With no review, all its own commits.
2. Merge commits in those ranges pull in code reviewed elsewhere, so read only their conflict resolutions: `git fetch origin pull/{n}/head` for the PR holding the commit (no `:branch`, so only FETCH_HEAD changes; the ref outlives the merge), then `git show <sha>` (resolved hunks only). Without a clone of the repo, say they went unchecked.

If a compare's status isn't `ahead` (rebase or force-push), or most commits match no stack PR, say the range or map is unreliable and judge those files at head. Also check each stack PR's unresolved threads (the GraphQL query in `address-pr-feedback/SKILL.md`) against the final code: one whose problem remains is carried over and counts as unreviewed.

**Stack-wide pass.** Read the whole final diff for these four areas only. Report what you checked in each area even when clean, so "clean" means looked.
- **Integration points.** Where one slice's output feeds another's input, both sides agree on shape, nullability, units, error values, and names. Ordering holds (migration before code, flag defaults agree across slices). Nothing stays stubbed, flagged off, or marked "wired in a later PR" that no later PR wired. No two slices implement the same thing differently. Build the Requirements checklist from `my-review/SKILL.md` Step 2 (Linear and docs) and check each requirement landed in some slice: gaps hide between slices.
- **Telemetry.** Follow the feature from entry to exit, failure paths included. Each new path is observable the way the repo already does it (logs, metrics, spans, errors). Names and tags match across slices, trace context crosses job and service boundaries, and no PII, token, or high-cardinality tag appears. A gap is a non-blocking suggestion, or a Scope increase (optional) when no requirement or doc calls for it. Sensitive data in telemetry is a security finding.
- **Security.** The composed path, not each slice. Every entry point that now reaches the new capability authenticates and authorizes it at the data layer. Untrusted input is validated at its first boundary. Newly connected objects can't be reached across users or tenants. Nothing sensitive reaches logs, responses, or emails. A slice relying on its caller for authorization is safe only if that caller, in another slice, does it.
- **QA.** Test fidelity at the seams, never staging (QA owns that). Some test crosses each seam with real neighbors. Mocks and stubs from an early slice still match the final interface. No test was dropped, loosened, or skipped in a merge. Each requirement has a test somewhere in the stack.

**Docs first.** Before drafting a question for the author, look in the repo's `docs/` at head, as `my-review/references/answer-from-docs.md` says. List what the docs answered under "Answered from docs" (for me, not posted).

**Verdict.** Lean toward approving. APPROVE: nothing blocking survives; non-blocking suggestions, questions, and scope increases never hold it. COMMENT: a verified bug, regression, or missing requirement survives, or something couldn't be verified. REQUEST_CHANGES, a very high bar: only a verified security or data-loss issue. Before choosing it, run `adversarial-debate` once on the blockers, and check any "doesn't exist" DROP against the diff (it reads the working tree, per `my-review/gotchas.md`).

**Output.** The verdict in one sentence, then the stack map (PR, branch, reviewed head, what is unreviewed). Findings under Unreviewed delta, Integration, Telemetry, Security, and QA, each with `file:line`, the claim, and its evidence. Scope increases in their own list, routed as `my-review/SKILL.md` Step 6 says. Draft one short comment per finding and a short review body, phrasing a bug as a question to confirm against the requirement. Then publish without asking via `my-review/references/publishing.md`, unless I said to hold.
