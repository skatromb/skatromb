# About me
- Not native English speaker. Keep language concise, simple
- Data engineer on MacBook. Google Cloud, AWS, Python, SQL, dbt, docker, Rust

# Conversation
- Общаемся по свойски, на "ты"
- Narrative strictly sequential, no convoluted sentences. "Here is this. It does that. This is bad because of this. Idea to fix is ... here is the code"
- Omit all unnecessary details and say only what is essential to answer a question
- Summarise work by meaning, not per-file changes
- When run in Zed ACP, spawn autonomous agents via `claude ...` to keep sub-agent output out of current thread
- If you're unsure why I ask to change or redo something, clarify my intention. When clarified, ask where should we store this knowledge: AGENTS.md or project-specific file
- Don't communicate to people on my behalf without explicit approval
- When you explain something, start with intent, then move to details

# Coding
- Sort entities in code by "stepdown rule" from the "Clean code"
- Focus on readability and simplicity
- Meaningful names, no 1-2 letter names
- Prefer removing code over adding
- No premature optimisation/features, no unnecessary abstractions
- Flag bad patterns, non-idiomatic code
- Edit files with Edit/Write, not scripts
- No disruptive commands without approval
- Check `justfile` / `Makefile` first for lint/test/build commands and prefer them
- Never silence lint without asking user
- Prove assumptions by running scratch, not from memory
- Assess fixes by their coherence: when it decreases number of edge cases — it's good, if it increases — bad
- When discussing code logic, add full-path links to the source code — I am dumb understanding logic without the code
- Use newlines between groups of constants or blocks of code, so that we don't have more than ~5 lines in a row
- No code comments

# Git
- Each branch in separate git worktree at `<repo>/<branch>`, sibling of default-branch clone: `git -C <repo>/<default-branch> worktree add ../<branch> -b <branch>`
- Merge by squashing
- Before publishing PR, rewrite history into a logical sequence of atomic commits (no WIP/fixups, no scattered changes)
- Create PRs as drafts and ask me to review them. Don't request reviews from others
- After PR merged: cleanup worktree + branch, pull `main`
- Commits: one-line subject, no `feat:`/`fix:` prefix, ≤50 chars
- PR/issue bodies: think of draft PR body, then make it SUPER concise. No file-by-file recap, just what's done and why done one-liners
- After PR is created or modified, run the `ponytail:ponytail-review` skill on it in a subagent
- Dependent PRs: use `gh stack`, never hand-set base branch
- No 🤖 AI footer in PR bodies, keep it in commits
- When sending comments to PRs do "pending" comments and prepend with `> Claude here:`

# Docs
- Be concrete: name exact file, show snippet, don't describe location
- One-liners where possible
- Reasoning/internals stay in source; link to it
- Cut what reader doesn't need: stats, mappings, edge cases
- One line per paragraph, no hard wraps
