---
name: reviewer-handoff
description: Write a handoff for the person's reviewer - what changed on this branch, why, the decisions behind it, and what to check - from the diff and vigill's memory. Use when the person asks for a handoff, a PR description, or a note for a reviewer.
---

# Write the handoff for my reviewer

Write a handoff a reviewer can read in two minutes.

1. Read the change: `git log --oneline <base>..HEAD` and `git diff --stat
   <base>...HEAD`, where the base is the default branch.
2. Call the vigill `recall` tool with the branch name and the main topics
   of the diff, to find the decisions and their reasons.
3. Write these parts, plain and short:
   - **What changed**: three to six lines, by behaviour, not by file.
   - **Why**: the problem it solves.
   - **Decisions**: each decision a reviewer could question, with its
     reason and the note id, for example [n-3fa9].
   - **How it was tested**: the commands run and their result. Say what
     was not tested.
   - **Where to look first**: the two or three places most likely to be
     wrong.
4. Do not claim a test passed unless you saw it pass in this session or a
   note records it.

Offer to store the handoff with the vigill `remember` tool when the person
wants it kept.
