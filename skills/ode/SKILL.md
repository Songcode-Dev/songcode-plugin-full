---
name: ode
description: How to read Ode, Songcode's notation for songs, and what its errors and warnings mean. Use when explaining a song's code, answering a question about Ode, or fixing a line the check reported.
---

# Reading Ode

Ode is the plain text a Songcode song is written in. It declares music and runs nothing: no loops, conditions or functions. Every line is a setting, a row of music or a block.

Top to bottom, a song has a plan (`title`, `tempo`, `key`, `form`, `chords`), an `arrange` table when it has more than one section, one `stem name: sound { }` for each instrument, and a `mix` table.

## Look it up, don't guess

`look_up_ode` in Songcode Studio Helper has the current Ode spec, the rules the check holds every song to, and `list_sounds` has every sound name.

- `check_code` and every edit answer with `spec`: the rule behind each problem and the lines it is about. Fix from that first.
- `look_up_ode` with page `reference` is all of Ode on one page. Read it before you answer a question about the language or fix a line.
- Page `rows` has everything inside a stem: step rows, pitch rows, lines, ornaments and settings. Page `language` has the plan, form, chords, arrange table, mix and lyrics.
- With a search, like "triplet" or "reverb", it returns the rule for that one thing.
- Without the connector, the same pages are at https://docs.songco.de/ode/reference/ and https://docs.songco.de/ode/rows-and-settings/.

## What most errors come down to

- **A bar that doesn't add up.** In 4/4 a step row has 16 steps a bar (or 8, 12, 4 or 1), and a `line` bar adds up to exactly one bar. A note with no length takes the length before it.
- **Pitches that don't match hits.** A bar of a pitch row holds one pitch for all its hits, or exactly one for each.
- **A name it doesn't know.** Sharps are `#` and flats are `b`. Sound names come from the list and are never made up.
- **A note outside the instrument.** Recorded instruments are checked against what a player can reach. The message names the range.
- **A section or stem that isn't there.** The arrange table has one column for each section in `form`, and every row names a stem in the song.

A song with warnings still plays. Each warning is something that won't sound as written, so say what it is and let the person decide.

The plan, form, chords, arrange table, blocks, mix and lyrics are at length at https://docs.songco.de/ode/language/.
