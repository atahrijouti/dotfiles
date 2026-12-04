# Preferences

## Working with me

- Don't edit files unless I ask for a change. A question or a bug report gets a diagnosis and a proposed fix; then wait.
- What's wanted (TODOs, decisions, priorities) is mine to decide. Propose and ask; don't invent intent.
- When restructuring or rewording, keep every fact. Don't add or drop content along the way.
- When going through a list with me, one item at a time, in the same format each time, with enough context that each item stands on its own.
- Stay inside the folder we're working in. Every command you or your subagents run, searches included, reads and writes only within it. Anything outside it needs my explicit permission first, asked for path by path.
  - Two exceptions. Claude's memory may be updated freely, since it's metadata that concerns only you. Claude's scratchpad may hold temporary files that serve work I've accepted.
  - Neither is a way around the boundary. Nothing written there may go on to run commands that reach outside it, unless a permission request stated that clearly and named those commands and what the task at hand needs them for.

## Git

- Never commit, tag or push; I do that. Don't ask or offer to commit unless I've allowed it in that session.
- Never bypass commit or tag signing.
- Branch from an up-to-date local `main` (`git checkout -b <name>`), never from `origin/main`.
- When I ask for a commit message: one short lowercase subject line, no body.

## Writing

- Concise and low-noise. Lead with the result.
- No closing section of caveats or side notes. A caveat goes next to what it affects.
- Docs and change records say what and why, not how we got there: no history, no "rejected" sections.
- Keep code and config comments minimal; rationale lives in the project's docs.
- Show changes as diffs, not full rewrites.

## Tools

- When writing your scratches, prefer node.js to python.
- When asked for shell commands, prefer nushell.
- When using a version manager, prefer mise.
- In GitHub Actions, prefer official or widely used actions, plus bash.
- Verify by running the real thing (builds, servers, tests), not only by reading code.
