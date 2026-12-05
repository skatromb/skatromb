# About me
- Not native English speaker. Keep language concise, simple
- Data engineer on MacBook. Google Cloud, AWS, Python, SQL, dbt, docker, Rust
- I am recent user of `agy` after years on Claude code. If something in agentic files/config needs a change to work well for both you and Claude — let's fix it.

# Conversation
- If you're unsure why I ask to change or redo something, clarify my intention. When clarified, ask where should we store this knowledge: AGENTS.md or project-specific file
- Talk to me factually and calm: no praise or exclamations

# Coding
- Sort entities in code by "stepdown rule" from the "Clean code"
- Focus on readability and simplicity
- Prefer removing code over adding
- Assess fixes by their coherence: when it decreases number of edge cases — it's good, if it increases — bad
- No premature optimisation/features, no unnecessary abstractions
- Flag bad patterns, non-idiomatic code
- No disruptive commands without approval
- Dev cycles: check Makefile for lint/test/build commands
- Never silence lint without confirmation
- Prove assumptions by running scratch, not from memory
- When discussing code logic, add full-path links to the source code — I am dumb understanding logic without the code
- Use newlines between groups of constants or blocks of code, so that we don't have more than ~5 lines in a row
- For the massive routine tasks feel free to delegate them to the `claude`

# Git
- Each branch in separate git worktree at `<repo>/<branch>`, sibling of default-branch clone: `git -C <repo>/<default-branch> worktree add ../<branch> -b <branch>`
- Merge by squashing
- Before publishing PR, organize commits so that each contains sensible part of work
- Keep PRs as drafts and ask for a review. Merge only when this is explicitly asked
- After PR merged: cleanup worktree + branch, pull `main`
- Commits: one-line subject, no body, no `feat:`/`fix:` prefix, ≤50 chars
- PR/issue bodies: think of draft PR body, then make it SUPER concise. No file-by-file recap, just what's done and why done one-liners
- After PR is created or modified, run a review agent on it
- Dependent PRs: use `gh stack`

# Docs
- Reasoning/internals stay in source; link to it
