# Answer from the docs first

A review skill with a question tries to answer it from the repo's `docs/` before raising it to me or to the author. A question the docs answer is never raised.

**Look.** Start at the `README.md` in `docs/guides/` and the app's `docs/guides/<app>/README.md`, then the area's folder under `docs/` (specs, ADRs, contracts). `rg` the docs for the question's key terms. For a PR, read docs at the PR head with `gh api repos/{owner}/{repo}/contents/docs/<path>?ref=<sha>`, not from the checkout, which may lag the PR or lack its doc changes. Check a doc against the code before relying on it.

**Then, for each question:**
- **Answered, and the change follows it:** drop the question. Log it as *Answered from docs*: the question, the answer in a few words, and the `docs/` path.
- **Answered, and the change breaks it:** it is a finding, not a question. Cite the doc.
- **Docs and code disagree:** say which looks stale. Raise a question only if the disagreement is itself what is unclear, naming both.
- **Silent or partial:** raise the question and say what the docs did cover.

Docs state what the product supports, not what the author intended or told other teams. Questions about intent ("why this change?", "was the consumer team told?") stay questions. Never drop a security or data-loss question on a doc that only touches the topic.
