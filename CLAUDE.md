---
type: index
updated: "2026-12-17"
tags:
  - index
---

# Kolin's Second Brain: read this first

This vault is Kolin's second brain. It started as an NQ/MNQ trading vault and now maps every area of his life. Any Claude session working here (Claudian, Claude Code, or a project thread with the folder) reads this note first, then the hub for the area the question touches. Nothing here needs a search before you know where to look.

## Kolin in five lines
- Trades NQ/MNQ futures through prop firms. Funded Alpha Futures 25k since Dec 8, 2026. See [[Prop Accounts]].
- Full-time job 9 to 5:30. Monday and Friday remote, Tuesday to Thursday in the office.
- Evening session (6 to 9 PM) is primary in Q1 2027. NY AM only for A+ setups planned in the 8 AM brief.
- 2027 goals: [[2027 Goals]]. Daily rhythm: [[Daily Routine]]. Why: [[2026 Year in Review]].
- Wants short answers with only what's needed. Full working preferences: [[Trader Profile]].

## Where to look
| Question is about | Open |
| --- | --- |
| Life overview, how all areas are going | [[00 Life Hub]] |
| Trading (system, rules, journal, briefs, accounts) | `Trading/` · hub: [[00 Trading Home]] · [[5 Rules]] · [[Decision Log]] |
| Another life area | `Areas/` hubs: [[Fitness]] · [[Sleep and Routine]] · [[Work]] · [[Relationship]] · [[Personal Growth]] · [[Options Paper Trading]] |
| A trade or session | `Trading/Journal/Entries/` (one note per entry, `YYYY-MM-DD`, ` 2` for extras) · [[Journal]] |
| A day of life (sleep, workout, mood, work, wins) | `Daily/` (`YYYY-MM-DD Daily`) · [[Daily.base]] |
| Weekly or yearly reflection | `Reviews/` · [[Weekly Recaps]] |
| Goals and the daily rhythm | `Goals/`: [[2027 Goals]] · [[Daily Routine]] |
| Briefs and game plans | `Trading/News/` |
| Outside models (TTrades, HTC) | `Trading/Outside Models/` |
| Captures Claude couldn't place | `Inbox/` (should stay near empty) |
| Templates | `Templates/`: [[Daily Note Template]] · [[Journal Entry Template]] · [[Weekly Recap Template]] |
| Images and the Knowledge Base PDF | `Attachments/` |

## Conventions
**Frontmatter on every new note**
- `type`: index · hub · daily · journal · review · goal · system · brief · note
- `area`: trading · fitness · sleep · work · relationship · growth · options (list if more than one)
- `date` (YYYY-MM-DD) for dated notes, `updated` for living notes
- `tags`: keep existing tags (journal, system, weekly-recap, goals, news)

**Links**
- Every note links up to its area hub, and hubs link to [[00 Life Hub]].
- A daily note links to that day's journal entries in `trading`.
- Rule changes get a dated line in [[Decision Log]]; open loops go in the area hub's "Open loops".

## Filing captures (do it right away)
When Kolin shares a thought, idea, to-do or anything to remember, file it straight into the right place in the same reply. Don't wait for the Sunday recap.
| Capture | Goes to |
| --- | --- |
| Trading idea, observation, setup thought | [[00 Trading Home]] "Notes", or [[Open Questions]] if it needs testing |
| Rule or system change | The system note + a dated line in [[Decision Log]] |
| Something from today's session | That day's journal entry |
| Workout, sleep, energy, mood for the day | Today's daily note (`Daily/YYYY-MM-DD Daily`) |
| Work, relationship, fitness, growth, options thought | That area hub's "Notes" (or "Open loops" if it's a to-do) |
| A to-do with an area | That hub's "Open loops" as `- [ ]` |
| Doesn't fit anywhere | `Inbox/`, and say so in the reply |
Add the date in front (`Dec 17:`) and tell Kolin in one line where it went.

## Saving from every chat (set up Dec 17)
Every chat saves what's worth keeping before it ends, so nothing stays stuck in one chat.
- **What:** trades and no-trade days, game plans and briefs, decisions and rule changes, ideas, open questions, life-area updates, and every chart Kolin shares.
- **Where:** the place the tables above give. Charts go to `Attachments/Journal/` as `YYYY-MM-DD HTF/CTF/LTF.png` (` 2` for extra entries) and to the Notion journal row.
- **Charts, both places, every time (set Dec 18):** whenever Kolin shares a chart in any chat (phone or Mac), that chat uploads it to the Notion row's HTF/CTF/LTF property as before **and** commits the same image to `Attachments/Journal/` in the same reply, then links it in the journal entry (`![[YYYY-MM-DD HTF.png]]`). Never skip the Notion upload because the vault has it, or the reverse. Charts Kolin adds straight into Notion are picked up by the nightly "Notion chart sync" scheduled task (9:12 PM ET), which copies any Notion chart the vault is missing into `Attachments/Journal/` and pushes. Any chat can do the same on the spot: `notion-fetch` the row, then `notion-get-file-content` on each HTF/CTF/LTF `notion-file-block://` reference (with `_save_result_to_file`) and commit the saved image. No Notion token needed.
- **How the chat reaches the vault, in order:** the GitHub repo `kegrogs/Kolins-Vault` (pull first, commit and push after; Obsidian Git on the Mac syncs it), then the Mac folder if it's connected, otherwise the project doc `claude/obsidian-staging/` plus a line in `claude/obsidian-pending.md` for the next session to file.
- **Before answering** a question about Kolin's trading or life, read this note and the relevant hub first.

## How Claude works in this vault
1. Read this note, then the area hub, then the specific note. Hubs hold the current state of each area, so most answers need only two reads.
2. For "how am I doing": the Daily base (sleep, workouts, mood, commitment) and the Journal base (trades).
3. Write new facts where they belong (area hub or the specific note), not in chat only. Keep notes short.
4. Never move or rename existing trading notes without Kolin's OK.
5. The Notion database "Trading Journal - Claude" is the source of truth for journal rows; the vault mirrors it.
