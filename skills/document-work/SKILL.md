---
name: document-work
description: Write up the work done in this session as an article in the person's ohm. Trigger on "document this", "write this up in ohm", "keep a log of what we did", "save the decisions to ohm", or at the end of a substantial task when the person asked earlier to keep a record.
---

# Document the work in ohm

In an ohm folder (an `AGENTS.md` starting "This is an ohm folder", and `collections/`), work with its files as that `AGENTS.md` says, not these tools. Otherwise read the `ohm` skill first if this session hasn't used ohm yet. This needs **Add**; putting it in a space they name needs the space to be one you can see.

## Steps

1. **Ask where, once,** if they haven't said. Suggest a space named after the project (`list_spaces` shows what exists). If they want a new space and you have **Organize**, `create_space`. Otherwise add the article without a space and say so.
2. **Write the article** (`add_block`, `kind: "article"`):
   - `title`: what was done, in a few words ("Retry logic for the sync command").
   - `text`: Markdown, in this order, short:
     - **What changed**: two to five lines a teammate could read.
     - **Why**: the decision and what it was weighed against.
     - **Where**: files, branches, PR or commit links (plain links, no secrets, no internal hostnames they didn't share).
     - **Still open**: what's left or unverified, if anything.
   - `spaces`: the chosen space.
3. **Say what you kept** and where, in one line, with the block's title.
4. **To fix it later,** use `edit_own_block` on the same block rather than adding a second one.

## Don't

- Paste whole diffs, logs or long code. Link to them, and keep at most a short snippet that explains a decision.
- Include credentials, tokens, customer data or personal details, even if they appeared in the session.
- Write it without being asked. Offer once at the end of a long task, and only if they've used ohm in this session.
