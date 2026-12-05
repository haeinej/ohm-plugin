---
name: organize-ohm
description: Tidy the person's ohm, sorting blocks into spaces, making spaces, and placing things on their boards. Trigger on "organize my ohm", "put these in a space", "sort my links", "make a space for…", "put it on my board". Needs the Organize permission.
---

# Organize ohm

In an ohm folder (an `AGENTS.md` starting "This is an ohm folder", and `collections/`), work with its files as that `AGENTS.md` says, not these tools. Otherwise read the `ohm` skill first if this session hasn't used ohm yet. This needs **Organize**. If the tools refuse, tell the person they can allow it in ohm → Settings → AI apps.

## Steps

1. **Look before you move.** `list_spaces`, then `list_blocks` (newest first) or `find` for the ones in question.
2. **Propose, then do.** Say in a few lines what you'll do: "Make a space *Rust* and put these 6 links in it; leave the 2 posts where they are". Wait for a yes when it's more than a handful of blocks, or when it makes new spaces.
3. **Do it:**
   - `create_space` for new spaces. Pick a title in the person's words, and one of ohm's colours only if they care.
   - `put_in_space` to add a block to a space. A block can be in several, so adding doesn't take it out of others; use `remove: true` only when they asked to move it.
   - `place_on_board` to put a space or a block on Home's board, or `board: <space id>` for that space's own board.
4. **Report** what moved, in one or two lines.

## Never

- Delete, empty or merge spaces. To remove one, `ask_first` with `action: "delete"`, and tell them it waits in Settings for their yes.
- Rename or recolour spaces they made. There is no tool for it; suggest they do it in ohm.
- Take blocks out of spaces you can't see. You won't see them, and the tools leave them alone.
