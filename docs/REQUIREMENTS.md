# Requirements

cleanspace 2.3. Each requirement has an ID. "Test" names the check in `tests/run.sh` that covers it,
or says how it is verified.

## Functional requirements

### Scanning and plan

| ID | Requirement | Test |
| --- | --- | --- |
| F1 | Measure every item before deleting anything, and show the plan grouped by section, with sizes. | dry run lists npm |
| F2 | Each item in the plan says how it comes back: rebuilds itself / re-downloads when needed / comes back on your next install or build / permanent. | dry run shows how it comes back |
| F3 | Items that are already empty are hidden and counted ("28 already clean"). | manual |
| F4 | Skipped items show why (app running, tool missing, Full Disk Access needed). | browser cache skipped while browser runs |
| F5 | `--dry-run` shows the plan and deletes nothing, with every mode. | dry run keeps files |

### Confirmation and control

| ID | Requirement | Test |
| --- | --- | --- |
| F6 | In a terminal, ask once: Enter cleans everything, numbers skip items, `n` cancels. Bad input asks again. | skipped item 1 kept, answer n cancels |
| F7 | `--yes` cleans without asking. Without a terminal and without `--yes`, nothing is deleted and the exit code is 2. | non-interactive without --yes exits 2 |
| F8 | Personal data (Downloads, backups, archives, AI models, Node versions, large old files, duplicate files, apps, unclaimed app data, Docker volumes) is never deleted except in `--review`, one item at a time, after `y`, or in `--all`, after the whole plan has been shown and confirmed (never with `--yes`). Everything except backups, Node versions, Ollama/Hugging Face models and Docker volumes goes to the Trash. | Downloads untouched |
| F9 | Exclusions in the config file match item names or paths, with `*` wildcards. An exclusion inside an item's folder protects the whole item. | excluded label kept |

### What gets cleaned

| ID | Requirement | Test |
| --- | --- | --- |
| F10 | Default tier: package manager, build tool, editor, Electron app and Docker caches that the owning tool rebuilds or re-downloads. | --yes removes npm/pip cache |
| F11 | Use a tool's own clean command when it is installed (`brew cleanup`, `go clean -modcache`, `uv cache clean`, `conda clean`). | manual |
| F12 | Docker: remove unused images and the build cache only. Containers, stopped ones included, and volumes are kept. | Docker reclaimable space is measured, Docker is pruned (stubbed docker) |
| F13 | `--deep` adds browser caches (never profiles), browser AI models, caches idle for 7+ days, the Trash or Recycle Bin, and project build folders for about 20 ecosystems (see README). | stale node_modules removed, .NET bin removed, Unity Library removed, .venv removed |
| F14 | A build folder is removed only if its project file is next to it, it is not inside a hidden folder, it is not tracked by git, and the project had no file edits in `--older` days (default 14). A `.venv`/`venv` must also hold `pyvenv.cfg`. | .venv that is not a virtualenv kept, virtualenv without a project kept, node_modules without package.json, git-tracked vendor kept, recently edited project kept, hidden folders not searched |
| F15 | Caches of running apps (browsers, Xcode) are skipped. On macOS an interactive run offers to quit an app holding over 100 MB of skipped cache, cleans it, then reopens the app. `--yes` and the schedule never quit apps. | browser cache kept while browser runs, offers to quit the running app, quit app is reopened, --yes never quits apps |
| F16 | Old versions are pruned and the current one is kept: Claude Code, Cursor Agent, JetBrains IDE caches, Xcode DeviceSupport (newest 2 kept). | manual |

### Automation and insight

| ID | Requirement | Test |
| --- | --- | --- |
| F17 | `--schedule [daily|weekly|off]` installs a launchd agent (macOS), a systemd user timer, or a cron entry (Linux). On macOS a script kept in a privacy-protected folder (Desktop, Documents, Downloads, iCloud Drive) is run from a copy in the state folder, refreshed by every manual run. | schedule copies a Desktop script, schedule runs the copy, a manual run refreshes the copy |
| F18 | `--auto` (what the schedule runs) cleans the default tier only when free space is below `auto_below_gb` (default 20). It sends a desktop notification, and suggests `--review` if space is still low. | manual |
| F19 | Every real clean is recorded. `--stats` shows total freed, the biggest wins, and how fast each cache grows back per week. | history rows are tab-separated, --stats lists what was freed, --stats reads rows written before 2.2 |

| F24 | If Docker Desktop's `daemon.json` keeps more than 5 GB of build cache, an interactive run offers to cap it at 5 GB (other settings untouched). | Docker cap is offered, Docker cap written, Docker cap not offered once capped |
| F25 | On macOS, swap over 2 GB is reported with the fix (restart). | manual |
| F26 | `--report` is read-only (no deletion, no questions, no lock). It shows the `--deep` plan's biggest items and totals per tier; the biggest home folders; on macOS each app over 300 MB with its data and when it was last opened, and data folders no installed app claims; build folders per project labelled by last edit; the largest files; files over 100 MB with identical content (hard links excluded); Docker usage. macOS and Linux only for now. | --report deletes nothing, keeps old build folders, finds an identical copy, ignores same-size files with different content, labels an idle/active project |
| F28 | `--review` acts on what `--report` finds: duplicate files over 100 MB outside `~/Library`, hidden, build and app folders (the copy is trashed, the original kept); AI model files over 100 MB in code folders; on macOS, non-Apple apps over 300 MB that aren't running, weren't opened in 90 days and whose data didn't change in 90 days (app and data trashed), and app data over 300 MB no installed app claims by name, bundle id or vendor; Docker volumes over 1 MB no container uses. | review offers the copy, not the original; review offers model files in projects; review skips model files in build folders; review offers an unused Docker volume; review never offers a volume in use; review removes the unused volume on y; review offers an app with no record of opening; review leaves an app whose data changed recently; review offers app data no app claims; review counts a vendor's other folders as claimed |
| F29 | `--all` adds to `--deep`: build folders of active projects (`--older 0` unless given), every app cache not only idle ones (one item per cache over 50 MB), and, found by searching, Downloads entries, duplicate copies, AI model files, files over 1 GB untouched for 6 months, backups/archives/HF models/emulators/unused Node versions/Ollama models, unused apps and unclaimed app data (macOS), and unused Docker volumes. Your files go to the Trash (shown as such, and counted apart from what is freed); Docker volumes are permanent. `--all --yes` exits 2. | --all refuses --yes; --all plan has an active project's build folder, the duplicate copy, the model file, the big download, the unused Docker volume, a cache no rule names; --all moves the copy and the model to the Trash, keeps the original, removes an active project's build folder, keeps git-tracked build folders, deletes the unused volume |
| F30 | A path that is already in an item, or inside a folder that is, is not added to another item (no double counting, no deleting twice). On macOS, `--deep` also looks for idle caches in `~/.cache`. | --all plan has a cache no rule names |
| F27 | Code folders that are the same folder under two names (`~/code` and `~/Code` on a case-insensitive disk) are searched once. | --report lists a folder once, whatever its case |

### Lifecycle

| ID | Requirement | Test |
| --- | --- | --- |
| F20 | `--config` creates a commented config file and shows the active settings. Bad lines warn and are ignored. | --config creates file, bad config line warns |
| F21 | `--update` downloads, checks syntax and version, then atomically replaces the script. A git checkout updates with `git pull`. | manual |
| F22 | `--remove` deletes the script, schedule, config, history and the shell-rc lines, and leaves the rest of the rc file alone. | --remove tests |
| F23 | `--version`, `--help`. Unknown options exit 1. | --version, unknown option exits 1 |

## Non-functional requirements

| ID | Requirement | How |
| --- | --- | --- |
| N1 | **Safety:** never delete outside `$HOME`, the cache/config dirs, or folders passed to `--deep`. Never `/` or `$HOME` itself, or paths with `..`. | `safe_path`. Test: symlink target survives |
| N2 | **No root:** never calls `sudo`. The only password prompt is Homebrew's own uninstaller in `--review`, after you agree. | code review |
| N3 | **No surprise data loss:** browser profiles, cookies, Docker volumes, containers, Maven's local repo, Poetry virtualenvs and Apple's own caches are never touched. | code review |
| N4 | **Concurrency:** one run at a time (lock with PID). A stale lock from a crashed run is taken over. | lock tests |
| N5 | **Interrupts:** Ctrl-C stops the current deletion, reports what was freed so far, records it, and exits 130. | manual |
| N6 | **Portability:** macOS (bash 3.2, BSD tools), Linux and WSL (GNU tools) via `cleanspace`, and Windows 10/11 via `cleanspace.ps1` (Windows PowerShell 5.1 or PowerShell 7). Same options, output and config format everywhere. No dependencies beyond a standard system. | CI on macos-latest (system bash 3.2), ubuntu-latest and windows-latest (PowerShell 5.1 and 7) |
| N15 | **Safe to rewrite mid-run:** the whole script is parsed before it runs (its body is one `{ ... }` block), so a copy rewritten in place while a run waits at a prompt (an editor, a dev checkout, the schedule's copy being refreshed) doesn't break that run. | script edited mid-run finishes the run, has no syntax error |
| N14 | **Windows deletion safety:** never follow junctions or symbolic links when measuring or deleting (pnpm and `npm link` use them). Locked files are skipped, not fatal. | tests/run.ps1: junction target survives |
| N7 | **Speed:** a default scan finishes in under 30 s on a typical developer laptop. `--deep` cost grows with the size of the code folders. | measured: 16 s default, 18 s deep on the dev machine |
| N8 | **Accessibility and output:** honours `NO_COLOR` and `TERM=dumb`. No color, spinners or progress lines when output isn't a terminal, so logs stay clean. Plain-language messages. | code review |
| N9 | **Exit codes:** 0 done, 1 error, 2 needs `--yes`, 130 interrupted. | tests |
| N10 | **Quality gates:** shellcheck clean at warning level, the test suite passes on both OSes in CI. | `.github/workflows/ci.yml` |
| N11 | **Self-contained:** one file, installable with `curl`, upgradable in place without breaking a running copy (atomic `mv`). | install.sh |
| N12 | **Privacy:** no telemetry. History stays in `~/.local/state/cleanspace`. | code review |
| N13 | **Scheduled runs are polite:** low CPU and IO priority, logs trimmed to about 1 MB, missed runs catch up after sleep (launchd, `Persistent=true`). | schedule() |
