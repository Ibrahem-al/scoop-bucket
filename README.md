# Scoop bucket for loadcap

[loadcap](https://github.com/Ibrahem-al/loadcap) is a local build queue for parallel coding agents: when Claude Code, Codex or several terminals build and test at once, a command waits until enough CPU and RAM are free. **On Windows it is experimental**: [what works there and what doesn't](https://github.com/Ibrahem-al/loadcap/blob/main/docs/faq.md#does-it-run-on-windows).

With [Scoop](https://scoop.sh), in PowerShell:

```powershell
scoop bucket add loadcap https://github.com/Ibrahem-al/scoop-bucket
scoop install loadcap/loadcap
loadcap init
```

`loadcap init` asks before it sets up the start at login and your agents. Then put `loadcap run --` in front of a build:

```powershell
loadcap run -- npm run build
```

**Upgrade:** when `loadcap status` shows no job, run `loadcap shutdown`, `scoop update`, `scoop update loadcap` and `loadcap init`. Without `scoop update` first, Scoop may not see the new version yet.
**Remove:** `loadcap agents uninstall --all` if you set up agents, then `scoop uninstall loadcap`.

The manifest is the one attached to each loadcap release. A workflow copies it here once a day, after installing it on Windows. Problems with loadcap itself: [its issues](https://github.com/Ibrahem-al/loadcap/issues).
