---
type: system
area: trading
updated: 2026-12-18
tags:
  - system
---

# Vault Automation

How the vault stays up to date on its own, from any chat on phone or Mac, with the Mac on or off. Set up Dec 18, 2026.

## How it flows
- **Hub:** GitHub repo `kegrogs/Kolins-Vault`. Every chat and scheduled task attaches it, pulls, commits and pushes. Rules for what gets saved where: [[CLAUDE]] ("Saving from every chat").
- **Mac:** Obsidian Git pulls on startup and every 5 min, and commits + pushes Kolin's own edits every 10 min. Mac off or Obsidian closed is fine: it catches up when opened. Give it a few seconds after opening before editing.
- **Fallback** if GitHub can't be reached: the Mac folder if connected, otherwise project doc `claude/obsidian-staging/` + a line in `claude/obsidian-pending.md`.

## Charts
- Shared in a chat → that chat uploads to the Notion row (HTF/CTF/LTF) **and** saves to `Attachments/Journal/` as `YYYY-MM-DD HTF/CTF/LTF.png` in the same reply.
- Added straight into Notion → the nightly sync copies it. Any chat can do it on request.
- Pulled through the Notion connector (`notion-get-file-content` on the row's file references). No Notion token needed.

## Scheduled tasks (cloud, push notification when done, no approval needed)
| Task | When (ET) | Saves to |
|---|---|---|
| Morning News Brief & Game Plan | Mon–Fri 8:45 AM | `Trading/News/YYYY-MM-DD News Brief` |
| Evening Game Plan | Sun–Thu 5:45 PM | `Trading/News/YYYY-MM-DD Evening Plan` |
| Notion chart sync | Daily 9:12 PM | `Attachments/Journal/` + links in the journal entry |

- Briefs have TradingView, Notion and GitHub connected; 3 TradingView chart calls each (daily limit).
- The original brief tasks from Dec 13 are paused, not deleted.

## Notes
- Dec 18: Notion token approach dropped; the connector does the job. The "Vault sync" Notion integration and `NOTION_TOKEN` are unused and can be removed.

Back to [[00 Trading Home]] · [[Decision Log]]
