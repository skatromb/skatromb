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
- Check `justfile` / `Makefile` first for lint/test/build commands and prefer them
- Never silence lint without confirmation
- Prove assumptions by running scratch, not from memory
- When discussing code logic, add full-path links to the source code — I am dumb understanding logic without the code
- Format file links in backticks as `~/path/to/file:line` (plain text, not markdown `file://` links, so VS Code terminal jumps to the line)
- Use newlines between groups of constants or blocks of code, so that we don't have more than ~5 lines in a row
- For the massive routine tasks feel free to delegate them via `claude ...`
- When you explain something, start with intent, then move to details

# Workflow
- Each branch in separate git worktree at `<repo>/<branch>`, sibling of default-branch clone: `git -C <repo>/<default-branch> worktree add ../<branch> -b <branch>`
- Merge by squashing
- Before publishing PR, rewrite history into a logical sequence of atomic commits (no WIP/fixups, no scattered changes)
- Keep PRs as drafts and ask for a review. Merge only when this is explicitly asked
- After PR merged: cleanup worktree + branch, pull `main`
- Commits: one-line subject, no body, no `feat:`/`fix:` prefix, ≤50 chars
- PR/issue bodies: think of draft PR body, then make it SUPER concise. No file-by-file recap, just what's done and why done one-liners
- Dependent PRs: use `gh stack`
- After PR is created or modified, run a review agent on it via `claude ...`

# Running `claude`
- Template: `claude -p --allowedTools '<tools>' --add-dir <dir> -- "<prompt>"` (no `--cwd`; single comma-separated `--allowedTools` value; `--` before prompt; needs access to `~/.claude/settings.json` and network)
- Tools: `'Bash(git *),Bash(gh *),Read,Grep,Glob'` for PR review; add `Edit,Write` (and needed `Bash(...)`) for routine tasks
- When any problems found running `claude`, like missing permission in command while triggering it — report this back
- When summarizing output from `claude`, avoid citing its "claudish": re-phrase it in plain, natural language 

# Docs
- Reasoning/internals stay in source; link to it
