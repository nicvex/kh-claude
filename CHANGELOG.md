# Changelog

## 1.2.1 – 2026-12-28

- The installer keeps the previous `www/CLAUDE.md` in `/root/foundation/backup/kh-claude/CLAUDE.md.bak` instead of `www/CLAUDE.md.bak` (no backup copies in the project tree); an old root-owned `www/CLAUDE.md.bak` is removed
- `kh-fixowner`: the backup folder is set the same way as in the other scripts (comment clarifies that the installer fills in both paths)

## 1.2.0 – 2026-12-28

- Backups and project memory moved from `www/claude-backups/` to `/home/users/<user>/claude-backups/`, next to `www/`. KeyHelp's `open_basedir` (`www:files:tmp`) keeps PHP out of it for all projects, with nothing to maintain
- Updating moves an existing `www/claude-backups/` as root (no symlink left behind); if both folders exist, nothing is moved and you get a warning
- The path is set once as `KH_BACKUP_DIR` in `/etc/kh-claude.conf`; the installer writes it into all scripts, `settings.json` and `CLAUDE.md`. It must be below `/home/users/<user>/` and not in `www/`, `files/` or `tmp/`
- `kh-fixowner` and `claude-root off` also cover the backup folder
- `www/CLAUDE.md`: only `foundation/` is excluded from the projects now
- Docs: KeyHelp's own backup most likely includes the database dumps from the backup folder; turn on encryption there

## 1.1.2 – 2026-12-28

- `/kh-optimize`: `kh-fpm undo` also runs in two steps (first without `-y`, then with `-y` after your explicit yes), because Claude's shell can't answer its question

## 1.1.1 – 2026-12-28

- `/kh-optimize`: Claude's shell can't answer questions, so `kh-fpm set` runs first without `-y` (shows the change, stops with "Cancelled"), and only after your explicit yes again with `-y`
- `/var/log/kh-claude-api.log` is root-only (0600) and records only paths and field names, no values (request bodies could contain passwords); existing logs are fixed on update
- Docs: Claude is *told* never to read the API key; in root mode it technically could

## 1.1.0 – 2026-12-28

- New `claude-root [minutes]`: temporary root mode for special cases (default 120, max 480 minutes). Only that session gets sudo; the rule expires by itself (sudo `NOTAFTER` + timer, also after a reboot), all root commands are logged to `/var/log/sudo-claude.log`. `claude-root off` revokes early, ends leftover root-mode processes and gives root-owned files in `www/` back; `claude-root status` shows the expiry
- Default unchanged: Claude prints root commands for you to run. It only mentions root mode for tasks with many root steps
- `kh-fixowner` rewritten in Python: walks paths without following symlinks (refuses paths that contain symlinks), skips hard links, only changes files not already owned by the user
- `www/CLAUDE.md`: shared `www/foundation/` folder, `/root/foundation/` for system scripts, docs and backups in root mode, never edit KeyHelp-generated files
- Own additions to `www/CLAUDE.md` survive updates: put them into `/etc/kh-claude.local.md`
- New `kh-cleanup`: overview of all backups (sessions, DB dumps, size, memory per project); `prune` deletes old backups (`--keep N`, `--newest`, `--days D`, `--all`); `compact` packs older sessions into one `.tar.gz`, gzips older DB dumps and moves old changelog entries to `MEMORY-archive.md`; `secrets` finds passwords, keys and tokens in the MEMORY files and `/root/foundation/docu` and replaces them with `[REDACTED]` (`--fix`). Shows what it will do and asks first; `-n` for a dry run
- New server tuning (special cases, root mode): `/kh-optimize` in Claude analyzes the server with `kh-analyze` (RAM, CPUs, OOM events, access logs of all KeyHelp users with peak load and quietest hour, PHP-FPM pools with real memory per worker and "max_children reached" warnings, MySQL/MariaDB statistics), proposes a plan for PHP-FPM pools and MySQL/MariaDB, asks, then applies it: MySQL via a separate drop-in config with backup, check and rollback; PHP pools per KeyHelp client with `kh-fpm` (KeyHelp API 2.16) or as exact panel steps. KeyHelp's own files are never edited
- New `kh-fpm show|set|undo`: PHP-FPM settings (pm, max_children, max_requests, spare servers) per KeyHelp client. KeyHelp only changes these by assigning a hosting plan, which copies all plan features; kh-fpm therefore saves a snapshot, copies the client into its own plan `kh-claude <client>` with only the PHP-FPM values changed, verifies the result and rolls back automatically if anything else changed
- `claude-root [minutes] --api` asks for a KeyHelp API key, kept in RAM only and deleted when root mode ends. Claude uses it only through `sudo kh-api` / `sudo kh-fpm` and is told never to read it; DELETE calls are blocked, all calls are logged to `/var/log/kh-claude-api.log`
- `www/CLAUDE.md`: never write secrets into MEMORY.md or the server docs, note where they are instead
- Installer also installs `sudo` and `python3` (missing on minimal systems)

## 1.0.2 – 2026-11-18

- Ubuntu support: `www/CLAUDE.md` names the actual OS (from `/etc/os-release`) instead of always "Debian"
- Installer stops early with a clear message on systems without apt
- README and website: Debian and Ubuntu

## 1.0.1 – 2026-11-18

- Update check now runs on every `claude` start (was once a day) and asks GitHub directly (Pages as fallback)
- `kh-claude-update` downloads the installer from the matching release tag

## 1.0.0 – 2026-11-18

First public release.

- Installs Claude Code from Anthropic's signed apt repository (fingerprint checked)
- `claude` for root always starts as the KeyHelp user, inside tmux (reattach after disconnect)
- Server context in `www/CLAUDE.md` (KeyHelp rules, one folder = one project)
- Automatic backups of changed, deleted and new files to `www/claude-backups/<project>/<date>_<session>/`
- Per-project memory `claude-backups/<project>/MEMORY.md`, loaded at session start
- `kh-fixowner`: give root-owned files in www/ back to the user (asks first)
- Database rules: read freely, dump and ask before writing
- Update check on start, `kh-claude-update`, daily Claude Code upgrade
