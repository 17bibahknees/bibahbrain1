# n8n Setup — Discord to Obsidian

Automate message routing from Discord to your vault.

---

## Overview

```
Discord → n8n → Obsidian files
```

---

## Option A: Self-Hosted n8n (Free)

### 1. Install

```bash
docker run -it --rm --name n8n -p 5678:5678 -v ~/.n8n:/home/node/.n8n n8nio/n8n
```

Access: http://localhost:5678

### 2. Create Discord Bot

1. https://discord.com/developers/applications
2. New Application → "Habib Brain Bot"
3. Bot → Add Bot → Copy Token
4. Enable: Message Content Intent
5. OAuth2 → bot scope → Read Messages permission
6. Invite to your server

### 3. Create Workflow

**Trigger:** Discord on Message
**Router:** Switch by channel name
**Formatter:** Format as markdown
**Writer:** Write to vault folder

### Channel Routing

| Channel | → File |
|---------|--------|
| #trade-journal | `01-trading/journal/[date].md` |
| #trade-diary | `01-trading/diary/[date].md` |
| #alpha-intel | `02-intel/alpha/[date].md` |
| #resources | `02-intel/resources/[title].md` |
| #life-inbox | `03-life/inbox/[date].md` |

---

## Option B: Make.com (Easier, ~$9/mo)

1. Sign up at make.com
2. Create scenario: Discord → file sync
3. Same routing logic

---

## Manual Alternative

If automation feels like too much:
1. Copy messages manually
2. Paste into Obsidian files
3. System still works, just more manual
