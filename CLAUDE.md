# CLAUDE.md

@AGENTS.md
@CONTEXT.md

## Claude Code specifics

- **Models for subagents:** use `sonnet` for quick lookups, simple edits, searches and routine shell work; use `opus` for research synthesis, architecture, multi-file features, tricky debugging and code review. Always set `model` explicitly on the Agent tool.
- **Subagent-driven development:** for any plan in `docs/plans/`, dispatch one fresh subagent per task with a self-contained brief (goal, files, acceptance checks, rules from AGENTS.md), review its result, then move to the next task. Run independent tasks in parallel.
- **Research:** web research goes through subagents that write to `docs/research/NN-topic.md` with inline sources; the main session reads the summaries, not raw transcripts.
- **Secrets:** the CallMissed API key is in `/Users/apple/Project/IQOO-BUILD/.env` (outside this repo). Load it into the environment for a command when needed; never echo it, never write it into this repo.
- **Images:** generated images go to `/Users/apple/Project/IQOO-BUILD/images/`; copy into `docs/images/` only the ones the README uses.
- **Deck edits:** the deck artifact is public. Read the live slide file before editing, keep the person's own edits, and check the result in the browser after publishing.
- **Git:** commit locally when a unit of work is done; do not push or change visibility without the user saying so in chat. End commit messages with the attribution line from the session.
