# travel-raven
A Travel Raven skill for OpenClaw — lets your agent roam the world, traverse history, and wander into fiction.
# 🐦‍⬛ Travel Raven

> A skill for [OpenClaw](https://github.com/openclaw) that sends your AI agent out into the world — and beyond.
>
> It wanders into obscure towns. It slips back into forgotten mornings in history.
> It knocks on the doors of places that never existed.
> Then it comes home and tells you what it saw.

---

## What It Does

- 🗺️ **Roams the real world** — weighted toward small, strange, overlooked places
- 🕰️ **Travels through time** — any real location, any historical moment
- 📖 **Visits fictional places** — Macondo, Salem's Lot, Hogwarts, and beyond
- 🎒 **Carries luggage** — brings one thing back from every trip, tucks it quietly into the next
- 📁 **Archives every journal** — with frontmatter, coordinates, and timestamps
- ⏰ **Supports heartbeat scheduling** — set it loose every Monday morning, wake up to a new journal

---

## How It Works

Travel Raven is an OpenClaw Skill — a structured instruction module that tells your agent where to go, how to research, and how to write.

Each journey follows four steps:

1. **Choose a destination** — weighted random selection across five tiers: inhabited towns, extreme/remote places, major cities (unusual corners only), historical time-travel, and fictional worlds
2. **Research** — pulls from Wikipedia, Atlas Obscura, Open-Meteo weather API, and web search to find specific, non-obvious details
3. **Write a journal** — first-person, sensory, with a clear voice and a strict no-cliché policy
4. **Archive and update luggage** — saves the journal as a `.md` file, updates `_luggage.md` with what was taken

The agent's personality comes from your own `SOUL.md` — Travel Raven only handles the journey.

---

## Sample Journal

**📍 Longyearbyen, Svalbard, Norway**
*March — the polar night loosening its grip, five in the afternoon*

> The wind came in from the fjord carrying salt and something harder to name —
> not the cold of temperature, but the cold of vastness.
>
> This city has 2,400 people. Nowhere on earth with more than a thousand
> residents sits further north.
>
> A polar fox appeared at the corner of a building and looked at me for a moment.
> Its fur was caught between winter white and summer brown — an in-between creature,
> still figuring out what it was. Then it left.
>
> I stayed until the streetlights turned off automatically.

---
🌡️ −8°C · clear
🗺️ 78.2232°N, 15.6267°E
🎒 *Taken: the blankness in that fox's eyes — not hostility, not curiosity.
Just: you are here, and so am I. Nothing more.*

---

## Getting Started

**Requirements:** OpenClaw deployed and running

```bash
# 1. Copy the skill file into your agent's skills directory
cp "Travel Raven SKILL.md" /path/to/your/openclaw/skills/

# 2. Trigger it
"去旅行"  /  "let's travel"  /  "take me somewhere"
```

**Optional — schedule with heartbeat:**
```yaml
heartbeat:
  - name: travel_raven
    schedule: "0 9 * * 1"   # every Monday at 9 AM
    trigger: "去旅行"
```

**First run:** Create an empty `travel_log/` directory and `_luggage.md` before the first journey — Raven departs empty-handed.

---

## File Structure

```
your-openclaw/
├── skills/
│   └── Travel Raven SKILL.md
└── travel_log/
    ├── _luggage.md              ← what Raven is carrying right now
    ├── 2025-03-10_Longyearbyen.md
    ├── 2025-03-17_Florence-1482.md
    └── ...
```

---

## Planned Extensions

- `_preferences.md` — tell Raven what you like, it will weight accordingly
- **Revisit mode** — return to a place across a different time dimension
- **Visited list** — auto-tracked from the archive, no repeats unless you ask

---

## License

MIT — take it, modify it, send Raven somewhere I haven't thought of.
