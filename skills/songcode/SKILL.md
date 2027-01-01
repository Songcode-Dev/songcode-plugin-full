---
name: songcode
description: Have Songcode make, change, publish and export songs, where a song is plain text in Ode, Songcode's music language. Use when the person asks for music, a beat, a loop, a song, or a change to one.
---

# Making songs with Songcode

A Songcode song is code in Ode: stems (one instrument each), an arrange table and a mix table. The Songcode app plays it and renders audio from it. Every song is saved to the person's account as a private draft with a link.

Songcode writes songs and stems itself, on its side, and that is the default: describe what the person wants and let Songcode write it. Write Ode yourself only when the person asks you to write it yourself. Before you write or change any Ode, call `learn_ode` once in the conversation: it returns the Ode skill, which teaches the language and lists every sound a song may name. `suggest_sounds` with the request and genre picks a sound for each part of a new song. Then check your song with `check_code` until it reads cleanly and save it with `save_draft`. Saving code takes no usage, and Songcode's own writer has no part in it, so say which of the two wrote a song.

## Writing a song

1. Call `compose_song` with the person's description as `prompt`. That is the only thing it needs.
2. Add an option only when the person said something it covers, and leave the rest out: Songcode decides them.
   - Basic: `genre` (an id from `list_genres`), `instrumentation`, `key` ("f# minor"), `tempo`, `length` (`loop` for a short loop, `full` for a whole song with sections), `vocals` (`auto`, `on`, `off`, with `singer` and `lyrics`), `adventure` (0 to 100) and `quality` (`fast`, `balanced`, `extra`, or `ultra` for a longer, more composed full song that takes several minutes).
   - Advanced, optional: `advanced`, one object with the finer controls, like `{ "drum_kit": "club", "swing": 30 }`. Use it only when the person asks for something in it.
3. A long song comes back as a job: call `get_composition` with it until it is done.
4. The Songcode player shows under the answer and plays the song. Give the draft's link too: it opens the song in the app.

Every Songcode account can use Songcode here. Without a subscription Songcode writes nothing, so you write the song: call `learn_ode`, write the Ode, check it with `check_code` until it reads cleanly and save it with `save_draft`. That is free. Tell the person that you wrote the song, not Songcode. Songcode writing songs and stems itself and `polish_draft` need a Songcode plan. If the person asks for one of those without a plan, say that it needs one and offer to write the song yourself. `get_account` shows which the account has.

## Changing a song

- Tempo, key, mix levels, pan, mutes, renaming or removing a stem: `edit_draft`, with exact edits. It changes only what was asked.
- A new part or a rewritten part: `add_stem` or `rewrite_stem`, with what it should play in `instruction`. Songcode writes it into the draft.
- A draft you wrote yourself that the person wants Songcode to improve: `polish_draft`. Songcode keeps the song, works on the playing, the sounds and the mix, and saves its version as a new draft beside yours. It takes usage as any writing by Songcode does.
- For anything bigger, ask for a new song with `compose_song`.

Ask before `delete_draft`, and before `publish_song`, which makes a public link anyone can play.

## Their account and public page

- Where to find something (the Studio, settings, their page): `get_account` has the links.
- Every account can have a free public page at songco.de/@tag to share published songs. `get_profile` reads it; `update_profile` sets it up the first time, with a tag the person picks, and changes the name, bio, links, look and which songs show. After `publish_song`, offer to put the song on their page.
- Ask before choosing a tag or making a page public.
- Some things need a Songcode plan (Songcode's own writing, the sounds `list_sounds` marks plan, instrumentations and `@` tags, some page looks, Radio). Say so only when the person asks for one of them. If `save_draft` refuses a sound, put the stem on an open one.

## What not to promise

The server returns code and MIDI, not audio. Audio, stems as audio, and playback are in the app, at the song's link. Do not describe how a song sounds as if you heard it.
