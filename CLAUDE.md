# Working in this repo

## Git
- Never commit to `main`. Start every task with: `git switch main && git pull && git switch -c <type>/<topic>`.
- Commit messages: Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:` …).
- Commits are unsigned and authored as `clenkasoft-agent`; don't change the Git identity or signing settings.
- When the task is done, push the branch and open a pull request:
  `TOKEN=$(printf 'protocol=https\nhost=github.com\n\n' | git credential fill | sed -n 's/^password=//p')`
  then `POST https://api.github.com/repos/clenkasoftdev/fde-startup/pulls` with title, head, base `main` and a body that says what changed and how it was tested. `unset TOKEN` afterwards.
- Never merge pull requests. A human reviews and merges.

## Environment
- Dev container with an egress allowlist (`.devcontainer/allowed-domains.txt`). If a host is blocked, say so and stop; don't look for workarounds.
- Python: uv (`uv add`, `uv run`). .NET: `dotnet`.
- Don't print, log or commit tokens or other credentials.