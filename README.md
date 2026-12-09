# fowardBot

A Telegram **userbot** that watches channels and groups for keywords and forwards every matching post to a chat you choose: your Saved Messages, or a private channel/group of your own. You control it entirely by typing slash-commands in that chat. It has no web UI and opens no ports.

It logs in as **your own Telegram account** (through Telegram's MTProto API, using [Telethon](https://github.com/LonamiWebs/Telethon)), so it can read any channel your account has joined, including channels that would never add a bot. An optional BotFather bot can send you a push alert for each match.

---

## Contents

1. [What it does](#what-it-does)
2. [What's in this repository](#whats-in-this-repository)
   - [Private files and secrets (not on GitHub)](#private-files-and-secrets-not-on-github)
3. [Step-by-step guide: deploy on Oracle Cloud (Always Free)](#step-by-step-guide-deploy-on-oracle-cloud-always-free)
4. [Running on any other Docker host](#running-on-any-other-docker-host)
5. [Moving to another computer (without GitHub)](#moving-to-another-computer-without-github)
   - [Adding the SSH key to the project on a new computer](#adding-the-ssh-key-to-the-project-on-a-new-computer)
6. [Using the bot](#using-the-bot)
7. [Configuration reference](#configuration-reference)
8. [Day-to-day operations](#day-to-day-operations)
9. [How it works](#how-it-works)
10. [Troubleshooting](#troubleshooting)
11. [Security and privacy](#security-and-privacy)
12. [Known limitations](#known-limitations)

---

## What it does

```mermaid
flowchart LR
    W["Watched channels / groups"] -->|"history poll every POLL_INTERVAL s"| P["Poller"]
    W -->|"live updates (when Telegram sends them)"| L["Live listener"]
    P --> M{"Keyword match?<br/>not seen before?"}
    L --> M
    M -->|yes| F["Native forward"]
    F --> C["Control chat"]
    F -.->|optional| N["Notifier bot posts a 🔔 alert"]
    N -.-> C
    U["You"] -->|"/add_keyword, /add_chat, …"| C
```

- **Keyword watching:** whole-word, case-insensitive, and multi-word phrases are supported (`rio de janeiro`, `rtx 5090`, `C++`).
- **Native forwards:** the original post (with media and source attribution) appears in your control chat.
- **Reliable delivery:** each watched chat's history is polled every 45 s by default (see [why](#why-it-polls)). Bursts of posts are worked through batch by batch, never skipped.
- **No backlog spam:** when the bot starts, or a chat is added, it records the latest post and only forwards posts made after that.
- **Configured from Telegram:** keywords and chats are changed with slash-commands and saved immediately. No restart needed.
- **Optional push notifications:** a userbot's own forwards don't notify you, so a small BotFather bot can post a `🔔 keyword — snippet` alert, which does.
- **Runs in Docker:** a single container with health checks, built for a free Oracle Cloud ARM VM but works on any Linux host with Docker.

---

## What's in this repository

| Path | What it is |
| --- | --- |
| `main.py` | Entry point. Reads settings from the environment, connects to Telegram (logging in interactively on the first run), runs the startup warmup, registers the listeners, and starts the poller and the heartbeat loop. |
| `handlers.py` | The bot's logic: slash-commands, the live listener, the history poller, safe forwarding (flood-wait and "forwarding restricted" handling), the `/chatid` helper, optional notifications, and `DIAG` logging. |
| `config_store.py` | Loads and saves the keyword list and watchlist (`config.json`). Saves are atomic (temp file → `fsync` → rename), so a crash never leaves a half-written file. A corrupt file stops startup rather than being overwritten. |
| `matcher.py` | Builds one regular expression from all keywords and finds whole-word, case-insensitive matches. |
| `requirements.txt` | Pinned dependencies: `telethon==1.36.0`, and `cryptg==0.4.0` (optional, faster encryption; prebuilt wheels exist for amd64 and arm64). |
| `Dockerfile` | Two-stage build on `python:3.11-slim`: the first stage builds the dependency wheels, the second installs only those wheels, so the final image has no compilers. |
| `docker-compose.yml` | The single `forwardbot` service: settings from `.env`, two named volumes, `restart: unless-stopped`, and a heartbeat-based health check. |
| `.env.example` | Template for `.env`: every setting explained (where to get each value), plus deployment notes (`VM_HOST`, `VM_USER`, `SSH_KEY`) that the bot ignores. Contains no real values. |
| `.gitignore` | Keeps secrets and local files out of git: `.env`, `*.session`, `__pycache__/`, `ssh*` (VM SSH keys), and `config/config.json` (left over from an older layout; the config now lives in a Docker volume). |
| `scripts/cloud-init.yml` | Oracle Cloud setup script that runs automatically on the VM's first boot: installs Docker, sets up a firewall allowing only SSH, adds 2 GB of swap, enables fail2ban and automatic security updates, and creates `~/fowardBot`. |
| `scripts/cloud-init.sh` | The same setup written as a shell script, for when you'd rather paste a script than cloud-config. Logs to `/var/log/cloud-init-fowardbot.log`. |
| `scripts/first-login.sh` | Run once after your first SSH login. Checks setup finished, asks for `API_ID`/`API_HASH`, builds the image, runs the Telegram login, checks the session was saved, then starts the bot in the background. |
| `scripts/init.sh` | Alternative to cloud-init for an **already running** Ubuntu server: does the same setup when run with `sudo`, safe to run more than once, then prints next steps. |

### Private files and secrets (not on GitHub)

Everything below is kept **out of git on purpose**. Keep a private copy of each item in a password manager or a private folder: never in the repo, chat or email.

| Item | Secret? | Where it comes from | Where it's used |
| --- | --- | --- | --- |
| `API_ID` / `API_HASH` | `API_HASH`: **yes** | <https://my.telegram.org> → *API development tools* | `.env` |
| `CONTROL_CHAT` | No | `me`, or the id `/chatid` shows in your control channel | `.env` |
| `NOTIFY_BOT_TOKEN` | **Yes** | @BotFather → `/mybots` → your bot → *API Token* (revoke it there if it leaks) | `.env` |
| `POLL_INTERVAL`, `LOG_LEVEL`, `DIAG` | No | Your choice (defaults in `.env.example`) | `.env` |
| `VM_HOST`, `VM_USER`, `SSH_KEY` | No | Oracle console → *Compute → Instances* (public IP); user `ubuntu`; path to your key | Your shell for `ssh`/`rsync` (the bot ignores them) |
| SSH private key `ssh-key-<date>.key` (this deployment: `ssh-key-2026-06-03.key`) | **Yes** | Downloaded **once** when the VM was created; Oracle can't show it again, so back it up | `ssh`/`rsync` to the VM |
| Telegram phone number and 2-step password | **Yes** | Your Telegram account | Typed once, at the first login |
| Telegram session `userbot_tl.session` | **Yes**: full access to your account | Created by the first login | `fowardbot_session` volume |
| `config.json` (keywords and chats) | No | Your `/add_…` commands | `fowardbot_config` volume |
| `__pycache__/` | No | Running Python locally | Nothing; safe to delete |

**Private env file.** Keep your master `.env` outside the project, e.g. as `fowardBot.env` in a private folder, and copy it in when needed. `.env.example` explains every variable. If you edit it on Windows, save it with LF line endings.

```bash
cp /path/to/private/fowardBot.env .env           # from WSL, a Windows folder is /mnt/c/Users/<you>/...
set -a; . ./.env; set +a                         # load VM_HOST, VM_USER, SSH_KEY into your shell
ssh -i "$SSH_KEY" "$VM_USER@$VM_HOST"            # connect to the VM
scp -i "$SSH_KEY" .env "$VM_USER@$VM_HOST":~/fowardBot/.env   # first-login.sh then skips the credential prompts
```

**SSH key.** It lives in the project folder, where the `ssh*` rule in `.gitignore` keeps it out of git. Keep it on a Linux filesystem with `chmod 400`: ssh refuses keys others can read, and on WSL `chmod` doesn't work on `/mnt/c/…`. Never copy it to the VM. If it's lost, you'd need Oracle's recovery options (such as the instance console connection) or a new VM. To set it up on another computer, see [Adding the SSH key to the project on a new computer](#adding-the-ssh-key-to-the-project-on-a-new-computer).

**Docker volumes** (created by Compose; prefixed with the **lowercased folder name**, so `fowardbot_…` when the project lives in `~/fowardBot`):

| Volume | Mounted at | Contents |
| --- | --- | --- |
| `fowardbot_session` | `/sessions` | `userbot_tl.session` (your Telegram login) and `heartbeat` (used by the health check) |
| `fowardbot_config` | `/app/config` | `config.json` (your keywords and watched chats) |

Both survive restarts, rebuilds and `docker compose down`. Only `docker compose down -v` or `docker volume rm` deletes them.

---

## Step-by-step guide: deploy on Oracle Cloud (Always Free)

This takes you from nothing to a bot running 24/7 on a free Oracle Cloud ARM VM. Allow 20–30 minutes.

### Step 0: What you need

- A **Telegram account** that has **already joined** every channel or group you want to watch. The bot can only read chats your account is a member of.
- An **Oracle Cloud** account (the Always Free tier is enough).
- A computer with `ssh` (and `rsync` or `git` to copy the code). Linux, macOS, or Windows with WSL all work.
- A **private place for secrets** (a password manager or private folder) for your env file and SSH key. See [Private files and secrets](#private-files-and-secrets-not-on-github).

### Step 1: Get your Telegram API credentials

1. Open <https://my.telegram.org> and log in with your phone number.
2. Click **API development tools**.
3. Create an application. Name, platform and URL don't matter.
4. Copy the **App api_id** (a number) and **App api_hash** (32 hex characters).

> Treat these like a password: they identify your app to Telegram. Never commit them.

### Step 2: Create the Oracle Cloud VM

In the Oracle Cloud console: **Compute → Instances → Create instance**. Oracle renames these screens now and then, so look for the closest match.

1. **Image:** *Canonical Ubuntu 24.04*.
2. **Shape:** *Ampere → VM.Standard.A1.Flex*. 1 OCPU / 6 GB RAM is plenty (Always Free allows up to 4 OCPU / 24 GB in total).
3. **Networking:** keep the default VCN with a **public IPv4 address**. No ports beyond SSH are needed, because the bot only makes outbound connections.
4. **SSH keys:** choose *Generate a key pair for me* and **save the private key** (a file named like `ssh-key-2026-06-03.key`). Keep it somewhere safe, such as `~/.ssh/`. If you keep it in this project folder, `.gitignore` already keeps it out of git.
5. **Show advanced options → Management → Initialization script → Paste cloud-init script:** paste the whole contents of [`scripts/cloud-init.yml`](scripts/cloud-init.yml).
6. Click **Create** and note the instance's **public IP address**.

> If you get *"Out of capacity"* for the A1 shape, try another availability domain or try again later. This is common on the free tier.

### Step 3: Connect over SSH and wait for setup to finish

```bash
chmod 400 ~/.ssh/ssh-key-<date>.key                 # ssh refuses keys others can read
ssh -i ~/.ssh/ssh-key-<date>.key ubuntu@<public-ip>
```

On the VM, wait for the first-boot setup to finish (Docker install, firewall, swap, …):

```bash
cloud-init status --wait      # prints "status: done" when finished
cat ~/.cloud-init-done        # timestamp written by the setup script
```

> If you connected **before** setup finished, log out and back in once. That gives your session the `docker` group permission it needs to run `docker` without `sudo`.

### Step 4: Copy the project to the VM

Use **one** of the options below. The project **must** end up in `~/fowardBot` (spelled exactly like that), because `first-login.sh` looks there.

**Option A: from your computer with rsync** (run inside your local project folder):

```bash
rsync -av \
  --exclude '.git' --exclude '__pycache__' --exclude 'ssh*' --exclude '.env' \
  -e "ssh -i ~/.ssh/ssh-key-<date>.key" \
  ./ ubuntu@<public-ip>:~/fowardBot/
```

The excludes keep your SSH key and local `.env` off the server. `first-login.sh` will create a fresh `.env` there. If you already have a private env file, copy it to the VM first and the script will skip the credential prompts:

```bash
scp -i ~/.ssh/ssh-key-<date>.key /path/to/private/fowardBot.env ubuntu@<public-ip>:~/fowardBot/.env
```

**Option B: clone from GitHub** (on the VM). Note the explicit target folder name:

```bash
git clone https://github.com/leoopl/forwardBot.git ~/fowardBot
```

If the repository is private, either set up git credentials on the VM or use Option A.

### Step 5: Run the first-login script

On the VM:

```bash
bash ~/fowardBot/scripts/first-login.sh
```

What happens, in order:

1. **Checks:** setup finished, Docker works, and all project files are present.
2. **`.env`:** created from `.env.example`, and the script asks for your `API_ID` and `API_HASH` from Step 1. If you copied your private env file in Step 4, it's used as-is and nothing is asked.
3. **Build:** `docker compose build`. The first build takes a few minutes.
4. **Telegram login:** press Enter when asked, then answer Telethon's prompts:

   ```
   Please enter your phone (or bot token): +5511999999999
   Please enter the code you received: 12345
   Please enter your password:            ← only if you use two-step verification
   Signed in successfully as <your name>; remember to not break the ToS ...
   ```

   The code arrives **inside the Telegram app** (from the "Telegram" service chat), not by SMS.

5. Wait for the log line **`up — forwarding watched keywords to control chat`**, then press **Ctrl-C**. That stops only the temporary login container. Your session is already saved in the `fowardbot_session` volume.
6. The script **checks the session file exists**, starts the bot in the background (`docker compose up -d`), and shows the last 20 log lines.

### Step 6: Check it's running

```bash
cd ~/fowardBot
docker compose ps                    # STATUS turns "(healthy)" within ~2 minutes
docker compose logs -f forwardbot    # Ctrl-C stops following; the bot keeps running
```

A healthy startup log looks like this:

```
control chat: me
warmup: primed entity cache from 143 dialogs
warmup: control chat resolved id=123456789
watchlist: monitoring 0 chat(s)
up — forwarding watched keywords to control chat (poll every 45s)
poller: started (every 45s)
```

### Step 7: Configure it from Telegram

Open **Saved Messages** in any Telegram app (the default control chat) and send:

```
/help
```

The bot answers with the command list. Then add what you want to watch. Send each command as a **separate message**:

```
/add_chat @somedealschannel -1001234567890
```

```
/add_keyword RTX 5090
Rio de Janeiro
cupom
```

The second message adds three keywords at once: one per line, using Shift+Enter for the new lines. Check the result with `/list_chats` and `/list_keywords`. See [Using the bot](#using-the-bot) for every command.

### Step 8: Test it end to end

1. In Telegram, create a throwaway **channel** (any name), separate from your control chat.
2. Post `/chatid` in the test channel. The bot replies `chat id: -100XXXXXXXXXX`.
3. In Saved Messages, send these as two separate messages: `/add_chat -100XXXXXXXXXX`, then `/add_keyword zebra42`.
4. **Wait about a minute.** On its next cycle the poller records the channel's current latest post as its starting point, so anything posted before then counts as "old".
5. Post `hello zebra42` in the test channel.
6. Within `POLL_INTERVAL` seconds (45 s by default), the post appears in Saved Messages, and the logs show:

   ```
   forwarded (poll) chat=-100XXXXXXXXXX msg=3 via keyword='zebra42'
   ```

7. Clean up with `/remove_chat -100XXXXXXXXXX` and `/remove_keyword zebra42`.

### Step 9 (optional): Use a dedicated control channel and get push notifications

By default everything goes to Saved Messages, and **you get no notification** for forwards: Telegram never notifies an account about messages it sent itself. To get alerts:

**9a. Move the bot to a private channel**

1. Create a **private channel** (e.g. "fowardBot alerts").
2. Post `/chatid` in it. The bot replies `chat id: -100…`.
3. On the VM, set it in `.env` and apply it (`up -d` picks up `.env` changes; `restart` does **not**):

   ```bash
   cd ~/fowardBot
   nano .env                 # CONTROL_CHAT=-100…
   docker compose up -d
   ```

From now on, send commands **in that channel**. Saved Messages no longer responds.

**9b. Add a notifier bot**

1. In Telegram, talk to [@BotFather](https://t.me/BotFather), send `/newbot`, follow the prompts, and copy the **token**.
2. Add that bot to your control channel as an **administrator** with permission to **post messages**.
3. Set `NOTIFY_BOT_TOKEN=<token>` in `.env`, then run `docker compose up -d`.
4. The logs should now show `bot-ping notifications: enabled`. Each forward is followed by a `🔔 <keyword> — <snippet>` message from the bot, which **does** notify you (as long as the channel isn't muted).

You're done. The bot restarts automatically after crashes and VM reboots (`restart: unless-stopped`).

---

## Running on any other Docker host

Any Linux machine (amd64 or arm64) with Docker Engine and the Compose plugin works. On a fresh Ubuntu server you can run `sudo bash scripts/init.sh` to install and set up everything the cloud-init script would.

```bash
git clone https://github.com/leoopl/forwardBot.git fowardBot && cd fowardBot   # no GitHub? see the next section
cp .env.example .env && nano .env      # set API_ID and API_HASH, or copy in your private env file instead
docker compose build
docker compose run --rm forwardbot     # log in to Telegram; Ctrl-C after "up — forwarding …"
docker compose up -d
docker compose logs -f forwardbot
```

Then continue from [Step 7](#step-7-configure-it-from-telegram).

> The code uses fixed in-container paths (`/sessions`, `/app/config`), so it is meant to run **in Docker**. Running `python main.py` directly on a host needs those directories to exist and be writable.

---

## Moving to another computer (without GitHub)

The git repository holds all the code: nothing else is needed to build the image. But four things live **outside git** and don't travel with a code-only copy:

| What | Where it lives | Needed on the new computer? | How to bring it |
| --- | --- | --- | --- |
| `.env` | Your private env file (e.g. `fowardBot.env`), copied into the project as `.env` | **Yes** | Copy your private env file in as `.env`, or rebuild it from `.env.example`. `API_ID`/`API_HASH` work on any machine; get the bot token again from @BotFather → `/mybots` → *API Token*; get `CONTROL_CHAT` with `/chatid`. |
| Telegram login (`userbot_tl.session`) | `fowardbot_session` volume, on the machine that **runs** the bot | **Yes** | Log in again on the new machine (simplest), or copy the volume. |
| Keywords and chats (`config.json`) | `fowardbot_config` volume, on the machine that **runs** the bot | Optional | Export/import it (see [Backups](#backups-and-moving-to-another-machine)), or add them again with commands. |
| SSH key (`ssh-key-*.key`) | Project folder (gitignored) | Only to manage the Oracle VM from there | See [Adding the SSH key to the project on a new computer](#adding-the-ssh-key-to-the-project-on-a-new-computer). |

The new computer also needs **Docker Engine with the Compose plugin**, and internet access to Docker Hub and PyPI for the build. GitHub access is not needed.

**1. Package the code.** Commit first: these commands only include committed work.

```bash
git bundle create ../fowardBot.bundle --all                                  # full history, one file
git archive --format=tar.gz --prefix=fowardBot/ -o ../fowardBot.tar.gz HEAD  # or: files only, no history
```

Neither includes `.env` or SSH keys. You can also copy the whole folder (zip, `tar`, USB stick), but that **does** include `.env` and the SSH key, so treat the copy as secret.

**2. Unpack it on the new computer**, keeping the folder name `fowardBot` (the volume names come from it):

```bash
git clone fowardBot.bundle fowardBot        # from the bundle
tar xzf fowardBot.tar.gz                    # or from the archive
```

Then copy your private env file in as `fowardBot/.env` over a private channel (`scp`, USB), not chat or email, and update its `SSH_KEY` path for this computer. If you'll manage the VM from here, also add the SSH key ([see below](#adding-the-ssh-key-to-the-project-on-a-new-computer)).

**3. Stop the bot on the old machine first:** `docker compose down`. Running both at once causes problems either way:

- **Same session file in two places at once:** Telegram permanently invalidates it (`AuthKeyDuplicatedError`), and you must log in again everywhere.
- **Two separate logins:** every match is forwarded twice.

**4. Start it on the new machine.** If you want to keep your keywords and chats, export `config.json` on the old machine first (see [Backups](#backups-and-moving-to-another-machine)). Then:

```bash
cd fowardBot
docker compose build
docker compose run --rm forwardbot     # log in; Ctrl-C after "up — forwarding …" (this also creates the volumes)
docker run --rm -v fowardbot_config:/c -v "$PWD":/in alpine cp /in/config.json /c/config.json   # optional: import ./config.json
docker compose up -d
```

**5. Clean up.** Once the new machine works, end the old machine's session in *Telegram → Settings → Devices*, and delete any `.env` or key copies you no longer need.

### Adding the SSH key to the project on a new computer

You need this to reach the Oracle VM (`ssh`, `rsync`, updates) from a new desktop. The key lives in the project folder, where the `ssh*` rule in `.gitignore` keeps it out of git.

**1. Bring the key over privately.** Copy `ssh-key-2026-06-03.key` (your VM's key) from your backup or the old computer by USB stick or `scp`. Don't send it by chat, email or a shared cloud folder.

**2. Put it in the project folder and lock it down.**

On Linux, macOS or WSL (on WSL, the project must be on the Linux filesystem, e.g. `~/projects/…`, **not** under `/mnt/c/…`, or `chmod` won't work):

```bash
cd ~/path/to/fowardBot
cp /mnt/c/Users/<you>/Desktop/ssh-key-2026-06-03.key .   # WSL example; on Linux/macOS copy it from wherever it is
chmod 400 ssh-key-2026-06-03.key                          # ssh refuses keys others can read
git check-ignore -v ssh-key-2026-06-03.key                # must print a line ending in the key's name (= ignored)
```

If `git check-ignore` prints nothing, the key is **not** ignored. Don't commit until `.gitignore` contains `ssh*`.

On native Windows (PowerShell, with the built-in OpenSSH client):

```powershell
cd C:\path\to\fowardBot
Copy-Item E:\ssh-key-2026-06-03.key .                     # e.g. from a USB stick
icacls .\ssh-key-2026-06-03.key /inheritance:r /grant:r "$($env:USERNAME):(R)"   # only you can read it
```

**3. Point your env file at it.** In `.env` (and in your master `fowardBot.env`), set the key's path on **this** computer and the VM's address. Don't use `<…>` placeholders in `.env`, because the shell reads `<` and `>` as redirections:

```bash
VM_HOST=203.0.113.10                                   # your VM's public IP (Oracle console → Compute → Instances)
VM_USER=ubuntu
SSH_KEY=~/path/to/fowardBot/ssh-key-2026-06-03.key
```

**4. Test the connection.** The first time, ssh asks you to confirm the server's fingerprint: type `yes`.

```bash
set -a; . ./.env; set +a
ssh -i "$SSH_KEY" "$VM_USER@$VM_HOST" 'cd ~/fowardBot && docker compose ps'
```

On native Windows: `ssh -i .\ssh-key-2026-06-03.key ubuntu@<public-ip>`.

**Optional shortcut.** Add this to `~/.ssh/config` (on Windows: `C:\Users\<you>\.ssh\config`):

```
Host fowardbot-vm
    HostName <public-ip>
    User ubuntu
    IdentityFile ~/path/to/fowardBot/ssh-key-2026-06-03.key
```

Then `ssh fowardbot-vm` works, and the Step 4 rsync becomes `rsync -av --exclude … ./ fowardbot-vm:~/fowardBot/`. If ssh complains, see [Troubleshooting](#troubleshooting).

---

## Using the bot

Send commands in your **control chat** (Saved Messages by default, or the chat set in `CONTROL_CHAT`).

**Who can send commands:**

- Saved Messages: only you.
- A channel: you, or any admin who can post there.
- A group: only your own messages; other members are ignored.
- Anywhere: **forwarded messages are never treated as commands.** A watched post that happens to start with `/remove_keyword` is just content.

### Keywords

| Command | What it does |
| --- | --- |
| `/add_keyword <phrase>` | Watch a word or phrase. Put **one per line** to add several in one message. Stored in lowercase. |
| `/remove_keyword <phrase>` | Stop watching it. Case-insensitive; also one per line. |
| `/list_keywords` | Show all keywords. |

### Watched chats

| Command | What it does |
| --- | --- |
| `/add_chat <id or @username>` | Watch a chat. Separate several with spaces, commas or newlines. Takes effect immediately; the poller records the chat's latest post on its next cycle, then forwards new matches. |
| `/remove_chat <id or @username>` | Stop watching. Several at once supported. |
| `/list_chats` | Show watched chats. `⚠️ forwards restricted` marks chats that block forwarding. |

### Utility

| Command | What it does |
| --- | --- |
| `/help` (or `/start`) | Show the command reference. |
| `/chatid` | Reply with the current chat's numeric id. Works in **any** chat, but only for messages you send yourself. Handy for finding channel ids. |

### Examples

```
/add_keyword Monitor BenQ Mobiuz EX3410R
RTX 5090
Rio de Janeiro
```
→ `✅ added 3: 'monitor benq mobiuz ex3410r', 'rtx 5090', 'rio de janeiro'`

```
/add_chat @durov, @telegram -1001234567890
```
→ `✅ watching 3: @durov (Pavel Durov), …` plus any entries that were duplicates or couldn't be found.

> **Channel and supergroup ids are negative** (`-100…`). If you type a 13-digit id starting with `100` without the `-`, the bot warns you and suggests the fix instead of watching the wrong chat.
>
> **"couldn't resolve … has this account joined?"** means your account isn't a member of that chat. Join it in Telegram, then `/add_chat` again.

### Keyword matching rules

- **Whole words only.** `car` matches "buy a car today", but not "cartoon" or "scarlet".
- **Case-insensitive.** `RTX 5090` = `rtx 5090`.
- **Phrases match exactly**, including single spaces: `rio de janeiro` doesn't match `rio  de janeiro` (two spaces).
- **Keywords ending in punctuation work**, e.g. `C++` and `.NET`.
- **Accents matter.** `cafe` does not match `café`. Add both forms if you need both.
- Text **and media captions** are checked. Media without a caption is ignored.
- Changes apply immediately. No restart needed.

---

## Configuration reference

### Environment variables (`.env`)

| Variable | Default | Description |
| --- | --- | --- |
| `API_ID` | *(required)* | Number from my.telegram.org. |
| `API_HASH` | *(required)* | 32-character hex string from my.telegram.org. |
| `LOG_LEVEL` | `INFO` | `DEBUG`, `INFO`, `WARNING` or `ERROR`. Below `DEBUG`, Telethon's own log is limited to warnings and errors, so the bot's lines stay readable. |
| `CONTROL_CHAT` | `me` | Where commands are read and forwards are sent. `me`/`self` = Saved Messages; a numeric id such as `-1001234567890` = a channel/group (find it with `/chatid`); or a `@username`. |
| `POLL_INTERVAL` | `45` | Seconds between history polls. Lower = faster forwards but more API calls (very low values risk Telegram flood limits). |
| `NOTIFY_BOT_TOKEN` | *(empty = off)* | BotFather token for 🔔 alerts. The bot must be an **admin** of a channel/group control chat. With `CONTROL_CHAT=me`, a bot cannot post to your Saved Messages: it would try to message you directly instead, which only works if you've opened a chat with the bot and pressed *Start*. Otherwise each match logs `notify failed`. |
| `DIAG` | *(empty = off)* | `1` logs every incoming message the live listener sees (chat id, match, first 100 characters). For debugging only: it logs message text from all your chats. |

`.env.example` also has **`VM_HOST`, `VM_USER` and `SSH_KEY`**: deployment notes for your shell (`ssh`/`rsync` to the VM). The bot ignores them. See [Private files and secrets](#private-files-and-secrets-not-on-github).

After editing `.env`, apply it with **`docker compose up -d`**. `docker compose restart` keeps the old settings.

### `config.json` (keywords and watchlist)

Stored in the `fowardbot_config` volume and rewritten after every change:

```json
{
  "chats": [-1001234567890, "@somedealschannel"],
  "keywords": ["rio de janeiro", "rtx 5090"]
}
```

You can edit it by hand while the bot is **stopped** (see [Backups and moving to another machine](#backups-and-moving-to-another-machine)). If the file is not valid JSON, the bot refuses to start rather than overwrite it.

---

## Day-to-day operations

Run these in the project folder (`~/fowardBot`):

| Task | Command |
| --- | --- |
| Follow logs | `docker compose logs -f forwardbot` |
| Status and health | `docker compose ps` |
| Apply `.env` changes | `docker compose up -d` |
| Restart (same settings) | `docker compose restart forwardbot` |
| Stop (keeps login and config) | `docker compose down` |
| Start again | `docker compose up -d` |
| ⚠️ Delete everything, including login and config | `docker compose down -v` |

### Updating the code

```bash
cd ~/fowardBot
git pull                      # or re-run the rsync command from Step 4 on your computer
docker compose up -d --build  # rebuilds the image and recreates the container
```

Your login and config live in volumes, so they survive updates.

### Logging in again

Needed if the session was revoked (e.g. you ended it in *Telegram → Settings → Devices*) or the session volume was deleted:

```bash
cd ~/fowardBot
docker compose down
docker volume rm fowardbot_session    # your keywords/chats are kept in fowardbot_config
docker compose run --rm forwardbot    # log in; Ctrl-C after "up — forwarding …"
docker compose up -d
```

Not sure of the volume names? `docker volume ls | grep -E 'session|config'`.

### Backups and moving to another machine

```bash
# Export config.json from the volume into the current folder
docker run --rm -v fowardbot_config:/c -v "$PWD":/out alpine cp /c/config.json /out/config.json

# Import it on another host (after the first build there), then restart
docker run --rm -v fowardbot_config:/c -v "$PWD":/in alpine cp /in/config.json /c/config.json
docker compose restart forwardbot
```

The Telegram login (`fowardbot_session`) can be copied the same way, but logging in again on the new host is simpler and safer.

---

## How it works

### Startup

1. `main.py` reads `.env` settings. If there is no session file and no interactive terminal, it exits with `no session file … run docker compose run --rm forwardbot first` (exit code 2), so a container that was never logged in fails loudly instead of hanging.
2. Telethon connects (and asks for your phone number and code on the first run).
3. **Warmup:** it goes through your dialogs to fill Telethon's cache of chats, finds the control chat's id, and looks up the id of every watched `@username`.
4. It registers the listeners (commands, live forwarding, `/chatid`, optional `DIAG`), then starts the heartbeat and the poller.

### Why it polls

A userbot session doesn't reliably receive real-time *push* updates for busy broadcast channels: Telegram simply doesn't send them, even while the account is subscribed and the channel is posting. Reading a chat's recent history on demand, however, always works. So the **poller is the main delivery path**:

- **First time it sees a chat**, it records the newest message id and forwards nothing. This is why existing posts are never replayed. It also happens after every restart, so **posts made while the bot was down are not forwarded**.
- **Each cycle**, it reads up to 100 messages **oldest-first, starting just after the last one it handled**. If more than 100 arrived, the next cycle continues from there (and logs `catching up next cycle`), so posts are never skipped.
- The **live listener** runs as well and forwards instantly when Telegram does push an update. A shared record of recent `(chat, message)` pairs (the last 4096) ensures a post seen both ways is forwarded once.
- Removing a chat clears its saved position, so re-adding it later starts fresh instead of replaying what was posted in between.

### Forwarding

- `safe_forward` uses Telegram's **native forward**, so media and the "Forwarded from" header are kept.
- **Flood limits:** on `FloodWait` it sleeps for the time Telegram asks, then retries once.
- **"Restrict saving content" channels** refuse forwards. The bot logs one warning for that chat, stops trying, and shows `⚠️` in `/list_chats`. Removing and re-adding the chat lets it try again.
- After a successful forward, if `NOTIFY_BOT_TOKEN` is set, it calls the Bot API `sendMessage` with `🔔 <keyword> — <first 140 characters>`.

### Persistence and health

- Every command that changes something saves `config.json` atomically (temp file → `fsync` → `os.replace`). A lock ensures two saves can't run at the same time.
- A heartbeat file (`/sessions/heartbeat`) is updated at startup and every 60 s. Docker's health check marks the container **unhealthy** if it's older than 3 minutes (allowing 120 s for startup).

---

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| Container keeps restarting; logs say `no session file … no TTY` | You never logged in. Run `docker compose run --rm forwardbot`, log in, press Ctrl-C, then `docker compose up -d`. |
| Bot doesn't reply to commands | Check you're typing in the **control chat** (`control chat: …` in the startup log). In a group, only your own messages count. Check `docker compose logs` for errors. |
| `/add_chat` says it couldn't resolve a chat | Your account hasn't joined it. Join it in Telegram, then add it again. Log: `watchlist: could NOT resolve @…`. |
| Matching posts aren't forwarded | Run `/list_keywords`: matching is whole-word and accent-sensitive. Wait at least one `POLL_INTERVAL`. Only posts made **after** the poller's first cycle on that chat (following `/add_chat` or a restart) are forwarded. Use `DIAG=1` to see what the live listener receives. |
| `chat … forbids forwarding` in the logs | That channel has "Restrict saving content" turned on. Telegram doesn't allow forwarding from it. |
| `notify failed … check NOTIFY_BOT_TOKEN` | Wrong token, the bot isn't an admin of the control chat, or `CONTROL_CHAT=me` (see [`NOTIFY_BOT_TOKEN`](#environment-variables-env)). |
| `FloodWait …` warnings | Too many API calls. Increase `POLL_INTERVAL` or watch fewer chats. |
| `docker compose ps` shows `unhealthy` | The event loop is stuck or crashed. Check the logs, then `docker compose restart forwardbot`. |
| Login code never arrives | It's sent inside the Telegram app (the "Telegram" service chat), not by SMS. |
| `config.json is malformed … refusing to overwrite` | The file in `fowardbot_config` isn't valid JSON. Fix it (see [Backups](#backups-and-moving-to-another-machine)) or delete it to start empty. |
| `docker: permission denied` on the VM | Your shell lacks the `docker` group. Log out and back in (or run `newgrp docker`). |
| ssh: `WARNING: UNPROTECTED PRIVATE KEY FILE!` | Others can read the key. Run `chmod 400` on it (on WSL, the key must not be under `/mnt/c/…`), or the `icacls` command on Windows. See [Adding the SSH key](#adding-the-ssh-key-to-the-project-on-a-new-computer). |
| ssh: `Permission denied (publickey)` | Wrong key, wrong user (must be `ubuntu`), or wrong IP. Check `VM_HOST` against the Oracle console, and that `SSH_KEY` points to the key created with the VM. |

---

## Security and privacy

- **The session file is your Telegram account.** Anyone holding `userbot_tl.session` can act as you. Protect the VM and any backups of the `fowardbot_session` volume, and turn on Telegram's two-step verification.
- `.env` contains your API credentials and (optionally) a bot token. It's gitignored; keep it that way.
- SSH private keys (`ssh*`) are gitignored. Don't copy them to the server (the rsync command in Step 4 excludes them). Back up the key and your private env file somewhere private: Oracle can't re-issue the key.
- The VM firewall allows only SSH inbound; fail2ban blocks repeated SSH login attempts; security updates install automatically.
- `DIAG=1` writes message text from every chat your account receives into the container logs. Turn it off when you're done debugging.
- Automating a user account is allowed through Telegram's API, but heavy or abusive use can get the account limited. Keep `POLL_INTERVAL` sensible.

---

## Known limitations

- **Latency:** forwards arrive within `POLL_INTERVAL` seconds (45 s by default), not instantly, unless Telegram happens to push the update live.
- **Downtime gap:** posts made while the bot is stopped are not forwarded after a restart. This is deliberate, to avoid backlog spam.
- **Albums:** only the message that has the caption (where the keyword is) is forwarded, not the whole album.
- **Text only:** captionless media, polls and stickers are never matched.
- **Accents and spacing** must match exactly (see [matching rules](#keyword-matching-rules)).
- **One control chat** per bot instance.
- **Watching the same chat twice** (once by id, once by `@username`) and then removing one entry stops monitoring until the next restart. Use one form per chat.
