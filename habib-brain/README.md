# Habib Brain

Your second brain for trading and life management.

---

## Quick Start

### 1. Obsidian
1. Download: https://obsidian.md
2. Open folder as vault → select `habib-brain`

### 2. Discord
Create private server with channels:
- `#trade-journal` — ALL trades
- `#trade-diary` — Reflections
- `#alpha-intel` — Market news
- `#resources` — Educational
- `#life-inbox` — Everything else

### 3. Claude Code
```bash
cd /path/to/habib-brain
claude
```

### 4. Automation (Optional)
See `docs/n8n-setup.md` for Discord → Obsidian sync.

---

## Daily Workflow

1. **Trade** → Post to `#trade-journal`
2. **Close** → Edit with outcome + evaluations
3. **EOD** → `/process-trades`
4. **Weekly** → `/weekly`

---

## Key Commands

| Command | Purpose |
|---------|---------|
| `/process-trades` | Parse entries |
| `/weekly` | Weekly review |
| `/coach` | Trading coach |
| `/life-coach` | Life planning |
| `/hypothesis ID` | View hypothesis |
| `/new-hyp "..."` | Create hypothesis |
| `/factors` | View all factors |

---

## Folder Structure

```
habib-brain/
├── 01-trading/       ← Trading brain
│   ├── journal/      ← Trade logs
│   ├── hypotheses/   ← Cat 3 & 4
│   ├── rulebook/     ← Cat 1
│   └── data/         ← JSON data
├── 02-intel/         ← Market intel
├── 03-life/          ← Life brain
└── docs/             ← Documentation
```

---

## Documentation

- `docs/discord-setup.md` — Channel setup
- `docs/n8n-setup.md` — Automation
- `docs/data-schema.md` — Data formats
- `docs/cheatsheet.md` — Quick reference
- `templates/` — All templates
