---
name: what-did-we-decide
description: Find what was decided about a topic in earlier sessions, with the reason and where it was said, from vigill's memory. Use when the person asks "what did we decide about X", "why did we choose X", or "did we already settle X".
---

# What did we decide about X

Answer from vigill's memory what was decided about the topic the person
names, and why.

1. Call the vigill `recall` tool with the topic in a few keywords.
2. If a note answers it, read the note in full. Then call the vigill
   `history` tool with the same keywords to find the session where it was
   said, and read the records around it.
3. Answer in this form:
   - **Decision**: one sentence.
   - **Reason**: one or two sentences, in the words of the session where
     possible.
   - **When and where**: the date and the session record id, for example
     [a1f7cbe7:412].
   - **Still true?**: check the code or the configuration the decision
     names. Say whether it still holds.
4. If two notes disagree, show both with their dates and say which is
   newer. If the newer one is wrong, call the vigill `correct` tool on the
   older or wrong one with the reason.

If nothing is found, say so plainly. Do not guess a decision.
