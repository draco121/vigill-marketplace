---
name: brief-me
description: Brief the person on this repository from vigill's memory - the decisions, rules, traps and open work that earlier sessions left. Use when the person asks to be briefed, asks "where were we", or starts work on a repository after a break.
---

# Brief me on this repo

Give the person a short briefing on the current repository from vigill's
memory. Use only what vigill returns and what you can see in the
repository now.

1. Call the vigill `recall` tool with the repository's name and the words
   "decision rule trap handoff". Then call it again with the current
   branch name, if there is one.
2. Read the newest handoff note in full (`recall` with its id), if there
   is one.
3. Check each note that names a file, function, flag or command against
   the code now. Drop a note the code contradicts, and say that you
   dropped it.
4. Write the briefing in this order, each part at most five lines:
   - **Where we left off**: the last handoff, in plain words.
   - **Decisions in force**: each with its reason.
   - **Rules and traps**: what to do and what to avoid.
   - **Open work**: what earlier sessions left unfinished.
5. Cite every note you use by its id, for example [n-3fa9], so the person
   can check it.

If vigill returns nothing, say that vigill has no memory of this
repository yet, and stop. Do not make up history.
