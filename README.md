# kh-claude

Run [Claude Code](https://code.claude.com) on Debian and Ubuntu servers managed with [KeyHelp](https://www.keyhelp.de), as the KeyHelp user instead of root.

Website: **https://nicvex.github.io/kh-claude/**

> Unofficial community project. Not affiliated with or endorsed by Anthropic or Keyweb AG.

## Install

As root, replace `user` with your KeyHelp username:

```bash
curl -fsSL https://nicvex.github.io/kh-claude/install.sh | bash -s user
```

Then start it:

```bash
hash -r
claude              # all projects in /home/users/user/www
claude shop.de      # straight into one project
```

On the first start, log in once (open the URL it shows in your browser and paste the code back). You need a Claude Pro, Max, Team, Enterprise or Console account.

Prefer a fixed version? Use a release tag instead of the latest:

```bash
curl -fsSL https://raw.githubusercontent.com/nicvex/kh-claude/v1.2.0/install.sh | bash -s user
```

## What it sets up

| Piece | What it does |
|---|---|
| Claude Code | Installed from Anthropic's signed apt repository; the key fingerprint is checked. |
| `claude` (root only) | Always starts Claude as the KeyHelp user, inside tmux. Run it again to reattach after a disconnect. |
| `www/CLAUDE.md` | Tells Claude it's on a KeyHelp server, that every folder is its own project, and what belongs in the panel. |
| Backups | Before Claude changes or deletes a file, the original goes to `/home/users/user/claude-backups/<project>/<date>_<session>/`, next to `www/`. KeyHelp's `open_basedir` keeps PHP out of it. New files are listed in `NEW.txt`. Projects stay clean. |
| Project memory | `claude-backups/<project>/MEMORY.md` holds structure, notes, open tasks and a changelog. It's loaded at session start and updated after each step. |
| `kh-fixowner` | Gives root-owned files inside `www/` and `claude-backups/` back to the user. Refuses paths with symlinks. Claude has to ask you before using it. |
| `kh-cleanup` | Overview of all backups, delete old ones, pack them, and remove secrets from Claude's notes (see [Cleaning up](#cleaning-up)). |
| `/kh-optimize` | Server tuning in Claude (root mode): analyzes RAM, traffic, PHP-FPM pools and MySQL, proposes a plan, applies it after your OK (see [Server tuning](#server-tuning)). |
| `claude-root` | Temporary root mode for special cases (see [Root mode](#root-mode-special-cases-only)). Off unless you start it. |
| Own rules | Put your own additions for `www/CLAUDE.md` into `/etc/kh-claude.local.md`; they survive updates. |
| Databases | Claude reads with the project's own credentials. Before any write it makes a dump and asks. |
| Updates | Update notice when you start `claude`, `kh-claude-update` to install, daily Claude Code upgrade. |

## Folder layout

```
/home/users/user/
├── www/
│   ├── CLAUDE.md
│   ├── foundation/               optional: shared resources, not a website
│   ├── shop.de/                  your project, untouched by backups
│   └── blog.de/
└── claude-backups/               outside www/: PHP can't read it (open_basedir)
    └── shop.de/
        ├── MEMORY.md
        ├── MEMORY-archive.md
        ├── 2026-11-18_14-02_abcdef12/
        │   ├── files/            originals before the first change
        │   ├── MANIFEST.txt      every action with time
        │   └── NEW.txt           files Claude created
        └── db/                   dumps before database writes
```

Up to 1.1.2 the folder was `www/claude-backups/`; updating moves it (as root, no symlink left behind). Another location: set `KH_BACKUP_DIR` in `/etc/kh-claude.conf` (below `/home/users/user/`, not in `www/`, `files/` or `tmp/`), move the folder there yourself, then run `bash /usr/local/share/kh-claude/install.sh`.

KeyHelp's own backup most likely includes the home folder, so the database dumps in `claude-backups/` end up there too. Turn on encryption for KeyHelp backups.

## Everyday commands

| Command | |
|---|---|
| `claude` / `claude <project>` | Start or reattach |
| `Ctrl+b` then `d` | Detach, Claude keeps running |
| `tmux ls` | List running sessions |
| `/resume` | Reopen an earlier conversation |
| `kh-claude-update` | Show changes and install a new version |
| `kh-cleanup` | Backup overview (more under [Cleaning up](#cleaning-up)) |
| `claude-root 60` / `claude-root off` | Root mode for 60 minutes / end it now (special cases only) |
| `claude-root 60 --api`, then `/kh-optimize` | Server tuning with a temporary KeyHelp API key |

## Updates

Every time you start `claude`, it checks GitHub for a new kh-claude version and tells you (takes at most a few seconds; if GitHub is unreachable, Claude starts normally). `kh-claude-update` shows the exact diff and asks before installing.

Settings live in `/etc/kh-claude.conf`:

```bash
KH_USER="user"
CLAUDE_AUTO_UPGRADE="yes"   # daily upgrade of Claude Code (signed apt repo)
AUTO_UPDATE="no"            # "yes" installs new kh-claude versions automatically
```

`AUTO_UPDATE="yes"` means your servers run whatever is published here as root, every day. Leave it off unless you control this repository.

## Cleaning up

Backups and notes grow over time. `kh-cleanup` (as root or as the KeyHelp user) shows what it will do and asks before changing anything; add `-n` for a dry run, `-y` to skip the question, or project names to handle only those.

```bash
kh-cleanup                       # overview: sessions, DB dumps, archives, size and memory per project
kh-cleanup prune                 # delete old backups, keep the newest 10 per project (and 10 dumps per database)
kh-cleanup prune --keep 3        # keep the newest 3
kh-cleanup prune --newest        # keep only the newest
kh-cleanup prune --days 30       # delete what is older than 30 days (the newest always stays)
kh-cleanup prune --all shop.de   # delete all backups of shop.de (MEMORY.md stays)
kh-cleanup compact               # pack all but the newest 3 sessions into one .tar.gz, gzip older DB dumps,
                                 # move changelog entries beyond the newest 30 to MEMORY-archive.md
kh-cleanup secrets               # list passwords, keys and tokens in MEMORY files (+ /root/foundation/docu as root)
kh-cleanup secrets --fix         # replace them with [REDACTED]
```

`secrets` only changes Claude's notes, never the backed-up project files (that would break restoring). Check the list before `--fix`: it matches patterns, so it can miss a secret or flag something harmless. No copy of a redacted value is kept.

## Server tuning

PHP-FPM pools and MySQL/MariaDB settings that fit the server's RAM and the real traffic:

```bash
claude-root 60 --api     # root mode + asks for a KeyHelp API key (hidden input, kept in RAM only)
```

Then type `/kh-optimize` in Claude. It works in steps:

1. **Analyze** with `kh-analyze` (read-only, you can also run it yourself as root): RAM, CPUs, swap and out-of-memory events, access logs of all KeyHelp users from the last 14 days (PHP requests per day, peak per minute, quietest hour), every PHP-FPM pool (settings, measured memory per worker, "max_children reached" warnings) and MySQL/MariaDB (buffer pool vs. data size, temp tables on disk, table cache, connections, slow log).
2. **Plan**: a RAM budget (OS reserve, MySQL, other services, PHP) and per change current, proposed and why. Busy sites get enough workers, quiet ones `ondemand`, pools without traffic data stay as they are unless they hit their limit.
3. **Ask**: nothing is changed before you approve, per area and per pool.
4. **Apply**: MySQL settings go into one separate file (`99-kh-claude-tuning.cnf`) after a backup of `/etc/mysql`, with a config check before a restart and automatic rollback if MySQL doesn't start. Restarts happen when you say, suggested at the quietest hour. PHP pools are changed per KeyHelp client with `kh-fpm` (see below), without a key you get exact panel steps. KeyHelp's generated files are never edited.
5. **Document** in `/root/foundation/docu/optimization.md`, including how to undo. Run it again after a few days to compare.

**How PHP-FPM changes work (`kh-fpm`).** KeyHelp (API 2.16) can change a client's PHP-FPM settings only by assigning a hosting plan, and that copies *all* plan features (limits, permissions, PHP settings) to the client. `kh-fpm set <client> max_children=8 ...` therefore saves a snapshot to `/root/foundation/backup/keyhelp-api/`, copies the client's current settings into its own plan `kh-claude <client>` with only the PHP-FPM values changed, shows the change and asks, assigns the plan, reads the client back and rolls back automatically if anything else changed. `kh-fpm show` lists all clients, `kh-fpm undo <client>` restores the previous values. Three client settings can't be read through the API (file limit, PHP environment variables, "change personal data" permission): check them in the panel after the first change.

The API key stays in `/run` (RAM, root only). Claude calls `sudo kh-api GET /...` or `sudo kh-fpm` and only gets the answers; the key is never in the chat or the process list. Claude is told never to read the key file, but that is a rule, not a technical barrier: in root mode it could. DELETE calls are blocked and every call is logged to `/var/log/kh-claude-api.log` (root only, field names but no values). `claude-root off` (or the timer) deletes the key; also delete or deactivate it in the KeyHelp panel afterwards. The API must be enabled in KeyHelp (*Admin area → Configuration → API*); restrict the key to the server's own IP. The URL is in `/etc/kh-claude.conf` (`KEYHELP_API_URL`, default `https://<hostname>/api/v2`).

## Root mode (special cases only)

Normally Claude prints commands that need root and you run them yourself. For a larger server task with many root steps you can switch on root mode for a limited time:

```bash
claude-root 60       # 1–480 minutes, default 120; opens the Claude session in tmux (/resume to continue)
claude-root status   # expiry
claude-root off      # end early
```

- Only the session started by `claude-root` gets sudo. Every root command is logged to `/var/log/sudo-claude.log`.
- It expires by itself (sudo `NOTAFTER` plus a timer, also after a reboot). Then leftover root-mode processes are ended and root-owned files in `www/` are given back to the user.
- Claude backs up changed system files to `/root/foundation/backup/` and documents changes in `/root/foundation/docu/`.
- **While root mode is on, the KeyHelp user is effectively root.** The session runs as that user, so anything that can run code as it (PHP, cron jobs, FTP/SSH logins, a hacked website) can take the session over. Keep the window short and turn it off when you're done.

## Security model

- Claude runs as the KeyHelp user. It can't touch other users, KeyHelp itself or system files.
- Without root mode, the only root action it can take is `kh-fixowner`, limited to `www/`, and you approve each call.
- Root mode exists only when you start `claude-root`, and ends by itself (see above).
- A KeyHelp API key exists only if you enter it (`claude-root --api`), only in RAM. Claude uses it through `kh-api`/`kh-fpm` and is told never to read it; in root mode it technically could, so load a key only for the tuning session.
- `sudo`, `mysql` and `mysqldump` always ask for permission.
- No KeyHelp API access unless you load a key for `/kh-optimize`. The panel stays yours.

## Uninstall

```bash
claude-root off 2>/dev/null   # if root mode is on
rm -f /usr/local/sbin/claude /usr/local/bin/claude-kh /usr/local/bin/kh-backup \
      /usr/local/bin/kh-memory /usr/local/bin/kh-claude-update /usr/local/sbin/kh-fixowner \
      /usr/local/bin/kh-cleanup /usr/local/sbin/kh-analyze /usr/local/sbin/kh-api /usr/local/sbin/kh-fpm \
      /etc/sudoers.d/kh-fixowner /etc/cron.daily/kh-claude /etc/kh-claude.conf \
      /usr/local/sbin/claude-root /etc/sudoers.d/zz-kh-claude-root /etc/kh-claude.local.md
groupdel kh-claude-root
rm -rf /usr/local/share/kh-claude
apt remove claude-code        # optional
```

Backups and memory files (`/home/users/user/claude-backups/`) and `www/CLAUDE.md` are left in place.

## License

MIT
