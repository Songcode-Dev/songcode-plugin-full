---
name: studio-helper
description: Work on the person's own Songcode songs with the Songcode Studio Helper tools. Use when they ask to check, explain, fix, edit, rearrange, copy or export a song or draft they have in Songcode, or mention the part they have selected in the Songcode Studio.
---

# Working on someone's song

The song is theirs. You read it, answer questions about it and make the changes they name. These tools have no way to write a song from a description, and that isn't the job here.

## Start from what they're looking at

1. Call `see_studio`. It says whether the Studio is open, which song is on screen, and which stem, section or lines they have selected. "This part" and "here" nearly always mean the selection.
2. With the Studio closed, use `list_songs` to find the song, and ask which one only if the name fits more than one.
3. Read before you change. `get_song` with `stem` reads one stem alone, and it shows the person where you're looking.

## Make the change they asked for

| they want | use |
|---|---|
| title, tempo, key, level, pan, mute, rename or remove a stem | `edit_settings` |
| a note, a row or a setting inside a stem | `edit_code` |
| sections moved, repeated, removed, renamed or resized, or who plays in them | `arrange_song` |
| to try something without touching the original | `copy_draft`, then edit the copy |
| Ode they have as text brought in | `import_song` |
| an empty song to write in | `new_draft` |

- Change only what they named. Leave the rest of the code as it is, character for character.
- Give `note` a few plain words on why ("bass down 3 dB, as you asked"). It shows beside the change in the Studio.
- When they ask what you'd change, say it in words and point at the place first. Edit when they say yes.
- Read the check that comes back. If your edit caused an error, fix it. If the error was there before, tell them and point at the line.

## Show, then tell

`point_at` marks a stem, a section or lines in the Studio with a short note. Use it to answer "where" and "which", and to show a problem before you fix it.

They can undo any of your changes in the Studio. If the song changed since you read it, read it again before the next edit. Their version always wins.

## What to leave to them

- Playing the song, publishing it, exporting audio and deleting it are theirs to do in the Studio. `export_song` gives `.ode`, `.songcode` and MIDI.
- You can't hear the song. Say what the code does, never how it sounds.
- If they ask for a new song from a description, say these tools work on songs they already have, and offer to start an empty one with `new_draft`.
