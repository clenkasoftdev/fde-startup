# fde-startup

This is a training course

## Development environment

All development happens in a sandboxed dev container: Claude Code, .NET 10 and Python with uv, behind an egress firewall that only allows approved hosts.

| | |
|---|---|
| **Dev container** | [SecureAiDevSetup](https://github.com/clenkasoftdev/SecureAiDevSetup) v1.2, `dotnet-python` variant |
| **Changes from the variant** | Name `fde-startup`; Jupyter extension added |
| **Python** | 3.13, managed by uv (`pyproject.toml`, `uv.lock`) |
| **.NET** | SDK 10 |
| **Notebooks** | VS Code Jupyter extension, `ipykernel` as a dev dependency |

### Prerequisites

The host set up as in SecureAiDevSetup phases 0–2: the hardened `dev` WSL distro with rootless Docker, and VS Code with the WSL and Dev Containers extensions.

### Open the project

1. Clone into WSL and grant the container access to the repo:

   ```bash
   $ git clone git@github.com:clenkasoftdev/fde-startup.git ~/src/fde-startup
   $ cd ~/src/fde-startup
   $ SUB=$(( $(grep "^$USER:" /etc/subuid | cut -d: -f2) + 999 ))
   $ setfacl -R -m u:$SUB:rwX,d:u:$SUB:rwX,u:$USER:rwX,d:u:$USER:rwX .
   ```

2. VS Code (**WSL: dev**) → **File → Open Folder** → `~/src/fde-startup` → **Dev Containers: Reopen in Container**.

3. In the container terminal, install the Python environment:

   ```bash
   node $ uv sync
   ```

> **Check:** the build log ends with **Firewall verification passed**, and `dotnet --version`, `uv --version` and `claude --version` work.

### Notebooks

Open a `.ipynb` file → **Select Kernel → Python Environments → .venv**.

- **Clear all outputs before committing.** Outputs are saved in the file and can contain data or tokens.
- A notebook that downloads data or calls an API needs that host in `.devcontainer/allowed-domains.txt`, followed by a rebuild. Refused hosts are listed with `grep 'allowed=0' /var/log/egress-proxy/access.log`.

### Git

- Commit and push **from inside the container**. Commits are unsigned and authored as `clenkasoft-agent`; don't change the Git identity or signing settings.
- Never commit to `main`. Start every task with `git switch main && git pull && git switch -c <type>/<topic>`.
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`, `chore:` …).
- When the task is done, push the branch and open a pull request against `main`, saying what changed and how it was tested.
- `main` is protected: a human reviews and merges every pull request. Each milestone is tagged.

See [`CLAUDE.md`](CLAUDE.md) for the full working rules.

### Updating the dev container

`.devcontainer/` is a copy, so runbook fixes don't arrive on their own. To take a newer SecureAiDevSetup release:
1. Diff its `dotnet-python` variant against `.devcontainer/`.
2. Apply the changes, keeping the project-specific ones listed above.
3. Rebuild, and update the version in the table.

## Setup history

| Tag | Change |
|---|---|
| `v0.0.0` | Dev container added (initially the base template) |
| — | Switched to the `dotnet-python` variant: the template lacked the SNI proxy prerequisites, so the firewall failed closed. Jupyter and a uv project added. |

| — | Agent working rules added (`CLAUDE.md`, #5); README Git workflow aligned with them: the agent commits unsigned as `clenkasoft-agent` from inside the container, works on task branches with Conventional Commits, and opens PRs that a human merges. |
