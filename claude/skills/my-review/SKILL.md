---
effort: xhigh
name: my-review
description: Rigorous code review modeled on OSS standards. Reviews local changes or GitHub PRs for correctness, cross-service contracts, idempotency, test fidelity, and performance. De-duplicates against existing review comments. Delegates deep investigation and systematic review to the `review-orchestrator` agent; keeps triage and the verdict in the main conversation.
---

# Code Review

Perform a thorough, high-quality code review. Works on local changes (unstaged/staged/committed) or GitHub pull requests.

The heavy lifting (parallel research subagents + systematic checklist application + lens-specific deep-dives) runs inside the `review-orchestrator` agent. This skill stays in the main window only for what genuinely needs you: triage confirmation, adversarial passes, and verdict choice.

## Getting Started

Determine what to review:
- If `$ARGUMENTS` contains a PR number or URL → **PR Mode** (fetch the PR diff via `gh`).
- If `$ARGUMENTS` is empty or `local` → **Local Mode** (review working tree changes via `git diff`).
- If `$ARGUMENTS` contains a branch name → review diff against that branch.

### Read this before producing any output

- `gotchas.md` — known failure patterns for this skill.

## Step 1 — Gather the Diff and Existing Feedback

**PR Mode — read-only via `gh`, never check out the branch.**

The PR diff is the source of truth. The local working tree is NOT — `main` is often behind remote, and other PR branches may not exist locally. Do not try to reach the PR's code through the filesystem.

**HARD CONSTRAINTS (PR Mode):**
- NEVER run `git checkout <branch>`, `git switch <branch>`, `gh pr checkout`, `git fetch origin pull/N/head:<name>`, or any command that changes the working tree, creates a local branch ref, or attempts to "get on" the PR branch.
- NEVER read PR-changed files from the local filesystem (`Read`, `cat`, `grep` on disk paths) and treat the result as the PR's code — that reads `main` (or whatever is checked out), not the PR.
- NEVER compare the PR against local `main` as a substitute for the PR diff. Local `main` is not authoritative; it may lag remote by days.
- The ONLY ways to read PR code are: `gh pr diff <number>` for the diff, and `gh api repos/{owner}/{repo}/contents/{path}?ref={sha}` for full file contents at PR HEAD (sha from `gh api repos/{owner}/{repo}/pulls/{number} --jq '.head.sha'`).

```bash
gh pr diff <number>
gh pr view <number>
gh pr view <number> --json files --jq '.files[].path'

# Full file contents at PR HEAD (when the diff alone isn't enough context):
sha=$(gh api repos/{owner}/{repo}/pulls/<number> --jq '.head.sha')
gh api repos/{owner}/{repo}/contents/<path>?ref=$sha --jq '.content' | base64 -d
```

Also fetch ALL existing review comments and conversation threads:

```bash
gh api repos/{owner}/{repo}/pulls/{number}/comments --paginate
gh api repos/{owner}/{repo}/pulls/{number}/reviews --paginate
gh api repos/{owner}/{repo}/issues/{number}/comments --paginate
```

Build an `existing_comments_index` of every issue already raised — file path, line range, substance summary, and `thread_root_id`. You will pass this to the orchestrator for dedupe.

If existing comments include any from **your own prior review pass** on this PR, treat this as a re-review and apply the **"Re-review means full re-review"** gotcha: re-read the full diff, re-read every comment (including issue-level threads where authors often explain what changed), and check whether prior findings are still valid or have been addressed.

**Local Mode:**

```bash
git diff                    # unstaged
git diff --cached           # staged
git log --oneline -5        # recent commits for context
```

The orchestrator will read every changed file fully (not just the diff hunks). You don't need to pre-read.

## Step 2 — Cursory Pass: Identify Review Lenses

Do a quick triage to pick which review **lenses** apply. Lenses drive which checklists the orchestrator applies and which deep-dive subsections appear in the final review.

### Inputs

- PR description, commit messages
- Linear issue, milestone, project, and team context, and the repo's `docs/` for the changed area (fetch them — don't infer; see Requirements checklist below)
- File-level scan of the diff: which areas changed? (backend / frontend / migrations / config / infra / tests / docs / dependency manifests)
- Existing reviewer assignments or labels on the PR

### Lens catalog

| Lens | Scrutinizes | Trigger signals |
|---|---|---|
| **Backend** | Data integrity, query performance, idempotency, error handling, transactions, race conditions, job safety | Server-side code, contexts, schemas, queries, jobs, workers |
| **Frontend** | Accessibility, responsive behavior, state management, render performance, UX consistency, design system adherence | UI components, hooks, stores, CSS, design tokens |
| **Full-stack** | Backend + Frontend with cross-layer wiring scrutiny | Both areas touched in one change |
| **Security** | Auth/authz, input validation, injection vectors, secrets, CORS/CSP, token handling | Auth code, input handlers, queries with user input, file upload, external API creds, security headers |
| **Architecture** | System boundaries, coupling, abstraction quality, scalability, contract design, migration paths | New modules/services, changes to module boundaries, new dependency directions, new infra patterns |
| **Ops** | Deployment safety, observability, failure modes, rollback paths, resource usage, configuration | Health checks, logging, feature flags, config files, deploy manifests, env vars, resource limits |
| **QA** | Test fidelity, coverage gaps, assertion quality, flakiness, test architecture | Test files added/modified, mocks/stubs, new modules without tests |
| **PM** | Requirements coverage, acceptance criteria traceability, scope creep, user-facing behavior | Linked ticket with detailed acceptance criteria, new user-facing behavior |
| **Performance** | Hot-path queries, N+1, caching, indexes, unbounded loops, large-table queries | Queries on large tables, hot endpoints, queue/concurrency changes, caching logic |
| **Migration safety** | Lock risk, down-migration safety, column types, advisory locks, backfillers | Migration files in the diff |
| **Dependency** | License, maintenance, attack surface of new packages | Lockfile changes, new dependency manifests |

If the change has no obvious lens fit, default to **Backend + Security + QA**.

### Requirements checklist

Always look for requirements, not only when a ticket is linked. Build one `requirements_checklist` from both sources below, each entry tagged with where it came from. Pass it to the orchestrator.

**Linear.** Find the issue from the PR description, branch name, commit messages, `$ARGUMENTS`, or a matching thoughts file in `~/.thoughts/work/`. If `$ARGUMENTS` names a milestone, project, or team instead, start there. Fetch each level that exists, using whichever were given or that the issue points to:
- **Issue** — description, acceptance criteria, sub-issues, parent, and comments where PM or design refine scope.
- **Milestone** — its description and target, and sibling issues that define what this change must not break or duplicate.
- **Project** — description, linked project documents and specs, and stated out-of-scope items.
- **Team** — team-level documents or conventions that set requirements. If no issue was found, search the team's open issues for one matching the change before concluding none exists.

**Repo docs.** Read the docs for the changed area: specs, ADRs and contracts under `docs/<area>/`, plus the product and convention rules reached from `docs/guides/` `README.md` and `docs/guides/<app>/README.md`. In PR Mode read them at the PR head, as `references/answer-from-docs.md` says. Documented behavior and conventions count as requirements.

Leave staging verification out of the checklist, such as a ticket's "verify in staging" criterion. QA owns it, so it is never a finding or a reason to withhold APPROVE.

When Linear and the docs disagree, or the change contradicts the docs, raise it as a Targeted Question naming both sources. When the change alters behavior the docs describe and doesn't update them, that's a non-blocking finding. If neither source has anything, say so in triage and add a Question asking the author where the requirements live (Step 4); review without them meanwhile.

Activate the **PM** lens whenever the checklist has entries.

### Human acknowledgements

Scan the diff for the triggers in `references/human-acknowledgement.md` and draft one comment per trigger, placed as that file says: inline when there are three or fewer, none of which holds back an APPROVE; one list in the review body when there are more, which rules out APPROVE (Step 7).

### Tracer triggers

Set `tracer_triggers.neighbor_commits_heuristic = true` if any of the diff's changed files appear in commits whose messages reference a closed Linear issue from `git log --since=60.days --name-only --pretty=format:'%H %s'`. This is the only signal that needs main-context git access — the others (PM lens active, ticket linked, requirements-audit escalated) are already known from triage.

### Plan-file lookup

Find the plan file by searching the contents of both `~/.thoughts/work/` and the current checkout's `.claude/tmp/` for the linked Linear issue ID, not by filename: `rg -il -w --glob '*.md' '<ISSUE-ID>' ~/.thoughts/work/ .claude/tmp/ 2>/dev/null` (a checkout may have no `.claude/tmp/`). Filenames vary in case and may not carry the ID, and `-w` keeps `MCP-11` from matching `MCP-1152`. `.claude/tmp/` is gitignored and holds many debug dumps, so the glob limits it to markdown; pass it as an explicit path, since `rg` skips ignored folders it finds on its own. Other tickets' files mention an ID as a blocker or sibling, so when several match, pick the one whose title line, `Branch:` line, or `.claude/tmp/<branch-name>/` folder names the ID or the branch under review, and ignore files that only mention it. If none clearly fits, treat it as no plan file rather than guessing.

If found, read its surfaces from the `work` file format: the files, modules, and `file:line` refs named in `## Context` and `## Slices`, plus anything the Goal, Slices, or `## Decisions` explicitly rule out of scope (exclusions are written inline, not under their own heading). Pass them as `plan_surfaces` to the orchestrator. `## Log` and `## Next` record progress rather than intent, so leave them out.

### Triage output

Produce a short triage block and show it to me before going deep:

```
### Review Triage
- **Intent:** <1–2 sentences in your words — what this change does and why>
- **Lenses identified:**
  - <Lens> — <one-line rationale grounded in the diff>
  - <Lens> — <one-line rationale grounded in the diff>
- **Requirements checklist:** <N> items from <issue / milestone / project / team / docs paths> | none found
- **Human acknowledgements:** <count> · <categories> (or "none")
- **Tracer triggers:** <list which fired, or "none">
```

Proceed automatically unless I override.

## Step 3 — Spawn the orchestrator

Invoke the `review-orchestrator` agent. Pass the full input bundle:

```
- mode: "pr" | "local"
- pr_number, repo, pr_head_sha (PR mode)
- diff_text (the unified diff)
- changed_files
- lenses (active lenses from Step 2)
- existing_comments_index
- requirements_checklist (or null)
- plan_surfaces (or null)
- tracer_triggers
```

The orchestrator spawns research subagents (`codebase-analyzer`, `codebase-pattern-finder`, `docs-researcher`, and conditionally `requirements-tracer`), reads the general checklist plus each active lens-skill's checklist, applies systematic review, and returns structured findings: Blocking Issues, Non-blocking Suggestions, Targeted Questions, What's Good, lens-specific deep-dive subsections, and (if the tracer ran) Related-Issue Regression Risks.

If the orchestrator returns an `## Error` block naming a missing input, surface it and stop — do not try to review with incomplete inputs.

## Step 4 — Questions for the Author

Questions raised during review are for the author to clarify, not for me. Don't pause to ask me any. The orchestrator has already tried to answer its Targeted Questions from the repo's `docs/`. Try the same on every question you add (a finding downgraded to a question, here or at Step 6, or any other open question), as `references/answer-from-docs.md` says. What the docs answer is not raised.

Turn each Targeted Question from the orchestrator and each question the docs left open into a numbered entry for the review's **Questions** section, worded to the author ("Could you clarify...?") even when the orchestrator phrased it for me. Every one goes into the posted review.

A question that only asks whether to add something beyond the requirements is a scope increase in question form: route it through the Step 6 Scope gate instead of listing it here. A question never blocks: only a verified defect does.

If the orchestrator returned no `### Targeted Questions` block and nothing else is open, skip this step. Carry the orchestrator's `### Answered from Docs` entries, and any you add, into the review.

## Step 5 — Format the Review

Take the orchestrator's output and the Step 4 questions, and structure the review as follows:

```markdown
## Review: [Brief description of what the change does]

### Verdict
**APPROVE** / **COMMENT** / **REQUEST_CHANGES** — [1 sentence: why this verdict, set by Step 7]

### Summary
[1-2 sentences demonstrating you understood the change and its purpose]

### Blocking Issues
[Only verified bugs, security issues, and regressions that no follow-up issue covers — see Step 6. Omit if none.]

#### 1. [Category]: [Concise issue title]
**File:** `path/to/file.ext:LINE`
**Problem:** [What's wrong and why it matters]
**Fix:**
[Concrete code suggestion — copy-pasteable, not vague guidance]

### Non-blocking Suggestions

#### 1. [Category]: [Concise title]
**File:** `path/to/file.ext:LINE`
**Suggestion:** [What to improve and why]
**Example:**
[Code snippet if helpful]

### Covered by Follow-up Issues
[Findings that would block but that an open downstream issue already covers — see Step 6. Omit if none.]

#### 1. [Category]: [Concise title]
**File:** `path/to/file.ext:LINE`
**Finding:** [What's wrong and why it matters]
**Tracked in:** [ISSUE-ID — title](url) — [one line: what in the issue covers this]
**Comment for the issue:** [the drafted Linear comment, posted in Step 8]

### Scope Increases (optional)
[Suggestions beyond this change's requirements, from the Scope gate in Step 6. None blocks or affects the verdict. Omit if none.]

**Not tracked** — raised for the author in the posted review body:
- **Scope increase (optional):** [what it adds and why it might be worth it] (`path/to/file.ext:LINE` if it has one). Entirely optional: the author decides whether to do it here, file a follow-up, or skip it. *Checked (for me, not posted):* [the issues and searches that found nothing covering it]

**Tracked in an issue** — nothing goes on the PR:
- **Scope increase (optional):** [what it adds] (`path/to/file.ext:LINE` if it has one). **Tracked in:** [ISSUE-ID — title](url) — [one line: what in the issue covers it]
  **Comment for the issue:** [the drafted Linear comment, posted in Step 8]

### Security Deep-Dive
[Only if the orchestrator returned this block — skip otherwise]

### Architecture Assessment
[Only if the orchestrator returned this block — skip otherwise]

### Performance Deep-Dive
[Only if the orchestrator returned this block — skip otherwise]

### Quality Deep-Dive
[Only if the orchestrator returned this block — skip otherwise]

### Requirements Traceability
[Only if the orchestrator returned this block — skip otherwise]

### Related-Issue Regression Risks
[Only if the orchestrator returned this block — skip otherwise]

### Human Acknowledgements
[Every trigger from Step 2. Three or fewer: each as its prepared inline comment with `path:line`. More than three: one list here in the body, each with `path:line` and its ask, and no inline comments. In local mode, the "Pending before PR" checklist. Omit only if none fired.]

### Questions
1. [Numbered, addressed to the author: a clarification only they can give.]

### What's Good
- [Specific positive callouts — not filler, real recognition of good decisions]

### Answered from Docs
- [A question the docs answered, so it was not raised: the question, the answer in a few words, and the `docs/` path. For me, not posted. Omit if none.]

### Dropped Findings
- [Findings that failed adversarial self-review — what was considered and why it was dropped]
```

## Step 6 — Adversarial Challenge on Findings

**Always** spawn the **adversarial-debate** agent to challenge every finding before presenting the review. Never skip this step.

Format all blocking issues and non-blocking suggestions as structured findings and pass them to the agent along with:
- The PR diff
- The file paths referenced in findings
- The requirements checklist (if built in Step 2)

The agent will return a verdict for each finding: KEEP, DOWNGRADE, REVISE, or DROP — with evidence.

**PR Mode caveat — apply the "Adversarial agent reads the working tree too" gotcha.** The adversarial agent reads the local filesystem (current branch, usually `main`), so for PRs that add new files, those files don't exist locally. When the agent DROPs or REVISEs a finding because something allegedly "doesn't exist," "is fabricated," or "cannot be found," verify the claim against the PR diff before applying the verdict. The diff is the source of truth; if the diff shows the file or identifier is present, override the DROP and KEEP the finding.

Apply the agent's verdicts:
- **KEEP**: present as-is
- **DOWNGRADE**: move from blocking to non-blocking, or from finding to question
- **REVISE**: update the claim or fix based on the agent's feedback
- **DROP**: remove entirely and note in the "Dropped Findings" section

If a finding is revised, retry the adversarial challenge on the revision (max 2 retries). If it still fails, drop it.

### Importance Filter

After applying the adversarial-debate verdicts, run the surviving findings through the importance filter in `references/importance-filter.md` to filter for importance before raising them.

Apply it at `strict` by default (override to `moderate` if QA, PM, or Architecture lenses are active; override to `loose` only if I explicitly ask for a thorough sweep).

Apply the returned verdicts:
- **KEEP** → present as-is in the chosen severity tier
- **DOWNGRADE** → move from blocking to non-blocking, or from finding to question
- **DEFER** → move to a follow-up note rather than a review comment
- **SCOPE** → Scope Increases (optional), routed by the Scope gate below
- **DROP** → remove entirely and add a one-line entry to "Dropped Findings" with the reason

### Scope gate

We build lean, MVP-first, so a suggestion beyond what the change's issue and the repo docs call for is a **scope increase**, as the filter's Scope gate defines it. It never blocks and never affects the verdict, but it is not hidden: label it **Scope increase (optional)** wherever it appears. The gate applies to every surviving finding and question, the orchestrator's non-blocking suggestions included, at every bar. Fixing a bug, security issue, or regression this change introduces is not one, and neither is a missing requirement: those stay findings.

Route each scope increase with the Follow-up coverage test below:
- **Tracked** (an open downstream issue covers it): draft a comment for that issue and put nothing on the PR. The comment says the review of this PR identified the suggestion, links the PR (the branch in local mode), cites `path:line`, and says what the issue's work could cover. It is a suggestion, not a requirement, and carries no verdict language. If the issue's comments already make the point, draft nothing and say so.
- **Not tracked**: raise it for the author in the review body, never as an inline comment. Say it is entirely optional and the author's call: do it here, file a follow-up, or skip it. Do not create the issue or write a fix as if it were required.
- **Only a closed issue names it**: drop it, citing that issue.

### Blocking bar

The checklists and gotchas name blocking *candidates*; this step decides what actually blocks. A finding stays **blocking** only if it is a verified bug, a security issue, or a regression. **Verified** means you traced it in the diff or at PR HEAD to a concrete input or state that goes wrong, or a test or check shows it; "could" and "might" don't count. A **regression** is behavior that worked before this change and no longer does.

Anything else the checklists call blocking — a missing requirement, a convention such as lazy imports or missing eval coverage, a design objection, a risk you couldn't trace to a failure — is DOWNGRADED to non-blocking and keeps its fix.

### Follow-up coverage

For each surviving blocking finding and each scope increase, look for an issue that already covers it. Start with what Step 2 fetched (sub-issues, siblings in the milestone and project, the parent, linked and blocking issues); if nothing there fits, search the team's open issues for the finding's behavior. A finding is **covered** only when all of these hold:
- The issue is open (not Done, Canceled, or Duplicate) and downstream of this change: a sub-issue, sibling, or related issue. Never this PR's own issue, and never an unrelated backlog ticket.
- Its description, acceptance criteria, or comments name this specific behavior, not just the same area.

A partial match covers only the part it names; the rest stays a finding (or an untracked scope increase). A covered finding is no longer blocking. Move it out of Blocking Issues into **Covered by Follow-up Issues**, with the issue link, one line on what covers it, and a drafted comment for that issue. A covered scope increase stays under **Scope Increases (optional)**, with the same link and comment.

Read the issue's existing comments (`list_comments`) first and draft nothing that already makes the point. The comment links the PR (the branch in local mode), cites `path:line`, and states the case the issue's work must handle. It carries no verdict language. Step 8 posts it.

### Post-Challenge Checklist

After applying verdicts, confirm:
- [ ] Blocking vs. non-blocking classification reflects the agent's severity calibration
- [ ] Every blocking finding is a verified bug, security issue, or regression
- [ ] Every covered finding names an open downstream issue that covers it, and none is still under Blocking Issues
- [ ] Every surviving finding passed the importance filter
- [ ] Every scope increase is labeled **Scope increase (optional)** and sits only under Scope Increases (optional), never under Blocking Issues, Non-blocking Suggestions, or Questions
- [ ] Every scope increase is routed by coverage: an open downstream issue gets a drafted comment and the PR gets nothing; otherwise the review body raises it as entirely optional
- [ ] No scope increase is really a bug, security issue, regression, or missing requirement, and none affects the verdict
- [ ] No comment duplicates anything already raised in existing review threads
- [ ] Findings are grounded in the diff (or the orchestrator's subagent research), not assumptions
- [ ] Dropped Findings section captures what was filtered out, with reasons

### Docs follow-up

This skill keeps no lessons of its own. When a surviving finding shows a convention or pitfall the repo's `docs/` (read in Step 2) doesn't state, ask one batched question before moving to Step 7:

> "Add any of these to the repo docs? [numbers, 'none', or 'all']"

For each yes, update the guide that covers the area, or add one and link it from that area's README. Follow the rules in `docs/guides/` `README.md` and check every claim against current code. In Local Mode, edit the working tree. In PR Mode, show the proposed text and leave the checkout alone — it isn't the PR's branch.

If I say "none," move on silently. Do not nag, and do not default to "all".

## Step 7 — Adversarial Verdict Challenge

Choose a verdict for the published review and adversarially challenge it. **Always** run this step.

### Propose a verdict

Pick one based on the surviving findings, and lean toward approving. Non-blocking suggestions, questions, covered findings, scope increases, and up to three human acknowledgements never hold an APPROVE back. The review carries covered findings and up to three acknowledgements as inline comments whatever the verdict, an APPROVE included; scope increases are never inline comments (untracked ones go in the review body, tracked ones only to their issue).

- **APPROVE** — no blocking issue, no more than three acknowledgements, and nothing below that calls for COMMENT. A change whose only feedback is non-blocking suggestions, questions, three or fewer acknowledgements, and covered findings is APPROVE.
- **COMMENT** — the default whenever a blocking issue survives, including a verified bug or regression. Also right when context was insufficient to fully verify the change (e.g. PR already merged before review, dependency on another PR). More than three acknowledgements rule out APPROVE: use COMMENT and list them all in the review body. It may replace an APPROVE when the change introduces a new integration (a new external service, third-party API, or cross-service contract), even if nothing blocks.
- **REQUEST_CHANGES** — the bar is VERY HIGH: a surviving blocking issue that is a verified security issue or data-loss issue, which no follow-up issue covers. Any other finding, however blocking, gets COMMENT: a bug, regression, missing requirement, convention, design objection, unverified risk, or preference.

### Challenge the proposed verdict

Spawn the **adversarial-debate** agent with:
- The proposed verdict
- The final surviving findings (blocking, non-blocking, covered with their issues, questions, deep-dive subsections)
- The triage from Step 2 (lenses, intent)

The agent challenges in **both directions** and returns:
- **KEEP** — proposed verdict stands
- **ESCALATE** — proposed verdict is too soft. Bump up with reason.
- **DE-ESCALATE** — proposed verdict is too harsh. Bump down with reason.

Prompts the agent should consider:
- Is this verdict too soft? Did you miss a blocker hiding in the non-blocking suggestions or deep-dive subsections, or a verified security or data-loss issue?
- Is this verdict too harsh? Is an APPROVE held back by something that isn't a blocking issue, or is a COMMENT or REQUEST_CHANGES resting on preference / style / "I'd write it differently"? Is each blocking issue a *verified* bug, security issue, or regression?
- For each covered finding or tracked scope increase: does the linked issue really cover it, or is the follow-up a stretch to avoid blocking or to avoid raising it? Is it open, downstream, and specific to this behavior?
- For each scope increase: is it really beyond the requirements, or is it a bug, regression, or missing requirement labeled optional so it escapes the verdict?
- If APPROVE: does every blocking-class category (correctness, security, contracts, migrations, requirements) have at least one piece of evidence it was actually checked?
- If REQUEST_CHANGES: is the worst finding a verified security or data-loss issue, or is it a bug, regression, or should-fix that belongs in a COMMENT?

### Apply the verdict on the verdict

- **KEEP** → write the verdict at the top of the Step 5 output as proposed
- **ESCALATE** / **DE-ESCALATE** → adopt the agent's recommended verdict and write a one-sentence rationale that names what tipped it. Escalate to REQUEST_CHANGES only on a verified security or data-loss issue; otherwise cap at COMMENT.
- A coverage claim the agent shows doesn't hold → return that finding to its tier (blocking if it meets the Step 6 bar, else non-blocking), drop its drafted issue comment, and re-propose the verdict.

## Step 8 — Publish

In PR Mode, publish the finished review and its follow-up issue comments by following `references/publishing.md`, without asking and without a preview. Invoking this skill is my explicit ask to post. The event is the Step 7 verdict. Publish once, after Step 7, never after a partial pass or lens. If I said to hold or draft only, skip this step and say so. End with the "Published" report from `publishing.md`; if a part fails, report which and why. Local Mode has nothing to publish.

## Guidelines

- Every blocking issue MUST include a concrete fix — write the actual replacement code, not a vague description of what to change.
- Every non-blocking suggestion SHOULD include example code when the alternative isn't obvious.
- Explicitly label severity on every comment: **Bug:**, **Suggestion (non-blocking):**, **Question:**, **Nit:**, **Noted (tracked in ISSUE-ID, not blocking):**, **Scope increase (optional):**.
- Ask rather than demand for things where the author may have context you lack — phrase as "Should we...?", "Could we...?", "WDYT of...?" rather than directives.
- Phrase a bug for the author to confirm against the requirement: say what the code does, what the requirement or docs say, and ask whether they disagree. It stays a claim until the author and the requirement settle it, which is why it earns COMMENT, not REQUEST_CHANGES.
- Write each finding in short, active sentences, one claim per sentence. If this conflicts with the two bullets above (ask rather than demand; a bug stays a claim for the author to confirm), those win. Never alter a quoted identifier, path, or condition.
- Focus on SUBSTANCE — don't bikeshed formatting, naming, or style unless genuinely confusing.
- Cross-service boundaries deserve extra scrutiny — this is where subtle bugs hide.
- Tests should test what they claim to test — vacuously passing tests are worse than no tests.
- NEVER re-raise an issue that already exists in the PR conversation — add to it or skip it.
- Reserve blocking status for verified bugs, security issues, and regressions — do not over-block on style, preference, or work a follow-up issue already covers.
- Build lean. A scope increase (a UI tweak, an enhancement beyond the requirements, or work another issue scopes) is never a defect: label it **Scope increase (optional)**, keep it out of blocking and the verdict, and route it by the Scope gate in Step 6.

## References

- `references/general-checklist.md` — cross-cutting blocking/non-blocking categories. Read by the orchestrator on every invocation.
- `references/human-acknowledgement.md` — triggers and comment shape for changes a person must confirm. Read in Step 2.
- `references/answer-from-docs.md` — how a question is answered from the repo's `docs/` before it is raised. Read in Step 4 and by the orchestrator.
- `references/publishing.md` — how the review and its follow-up issue comments are posted. Read in Step 8.
- `references/cross-service-contracts.md` — checklist for cross-service changes. Read by the orchestrator on every invocation.
- `references/team-review-patterns.md` — team-and-community review patterns distilled from a multi-developer PR mining pass. Created by a separate mining pass; the orchestrator reads it when present.
- `gotchas.md` — known failure patterns. Both this skill and the orchestrator agent read it.

## Gotchas

Read `gotchas.md` before starting work. The orchestrator agent reads it independently before producing findings. Patterns belonging in this skill's main flow (publish once, re-review means full re-review) are enforced here; patterns belonging in the deep investigation (lazy imports, cross-service contracts, brand capitalization, PR Mode constraints) are enforced inside the orchestrator.
