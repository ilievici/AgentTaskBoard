# Security

Agent Task Board runs agent programs on your PC, with your Windows account. This page says what the board does to
keep that safe, what it can't do, and how to report a problem.

## What the board does

- **It listens only on your PC.** The board opens on `localhost`. Other PCs on your network can't reach it, and web
  pages on other sites can't call its API.
- **It runs as you, not as admin.** Only the installer and an update ask for admin rights.
- **It checks every command an agent wants to run.** Commands that only read, local git such as `git commit`, and
  the build and test commands of the tools your repository uses run without asking. The board asks you on the task
  page for anything else. `git push` is blocked by default.
- **Always allow is per repository.** A rule you save applies only to tasks in that repository. Remove it in
  **Settings > Approvals**.
- **It keeps passwords encrypted.** The passwords of your connections are stored with Windows DPAPI. Only your
  Windows account can decrypt them.
- **It has no telemetry.** See [Privacy](PRIVACY.md) for every network call.

## What you should know

- **An agent can do what you can do.** It runs with your account, your files and your sign-ins. The board limits the
  commands it runs. It is not a sandbox.
- **Allowed build commands run code.** `npm test`, `dotnet test` or `pytest` run whatever the repository holds. Use
  the board on repositories you trust, or turn the switch off in **Settings > Approvals**.
- **Full control and Allow for all skip the checks.** With either one on, the agent runs every command without
  asking.
- **By default the agent works in your own clone.** It commits on a branch per task. Turn on a worktree per task in
  **Settings** to keep your folder as it is.
- **The agent sends what it reads to its provider.** That includes your prompts, the task documents and the code or
  documents in the task's folders.
- **Set a cost budget.** A new board starts with a daily budget of 20 USD. Change it in **Settings > Queue and
  budgets**.

## Check a download

The installer isn't signed, so Windows SmartScreen might warn you. Download it only from the
[releases page](https://github.com/ilievici/AgentTaskBoard/releases). GitHub shows a SHA-256 checksum next to each
file. To compare it with your download, run this in PowerShell:

```powershell
Get-FileHash .\AgentBoard-Setup-<version>.exe -Algorithm SHA256
```

The board checks the same checksum before it installs an update.

## Report a vulnerability

Report it in private. Open the [Security tab](https://github.com/ilievici/AgentTaskBoard/security/advisories/new)
of the repository and click **Report a vulnerability**. Say which version you use, from **Settings > About**, and
how to reproduce the problem. Please don't open a public issue for a vulnerability before it is fixed.

Only the latest release gets security fixes.
