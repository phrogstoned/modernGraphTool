# phrogstoned fork — modernGraphTool

This clone is configured as a **personal fork**, not the upstream repo.

| Remote | URL | Use |
|--------|-----|-----|
| **`origin`** | `https://github.com/phrogstoned/modernGraphTool.git` | **Push your changes here** |
| **`upstream`** | `https://github.com/potatosalad775/modernGraphTool.git` | Pull releases / sync only |

```powershell
# Sync upstream main (no push to upstream)
git fetch upstream
git merge upstream/main   # or rebase, on your branch

# Push theme / zaudio wiring
git push origin main
```

**Never** `git push upstream` unless you are contributing to potatosalad775/modernGraphTool via a PR from your fork.

Local Hangout 5128 data is wired via junction under `static/data/` (gitignored). Setup from graph-toolkit:

```powershell
..\graph-toolkit\scripts\setup-mgt-selfhost.ps1
```

See also `..\graph-toolkit\selfhost\README.md`.