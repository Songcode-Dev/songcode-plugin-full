# Songcode

Let your agent make music. Ask for a song, open it in the Songcode Studio, and change any note of it in words.

Every song is code in Ode, Songcode's music language: a stem for each instrument, an arrangement and a mix. Songcode's own audio engine plays it with synths and recorded instruments. We trained nothing on anyone's music.

## One plugin, three parts

| | what it does | where |
|---|---|---|
| **Songcode Generator** | writes loops and full songs, rewrites parts, publishes, exports | MCP, `https://studio.songco.de/mcp` |
| **Songcode Studio Helper** | works on a song you have open in the Studio, and shows each change where it happens | MCP, `https://studio.songco.de/mcp/helper` |
| **Ode spec** | the rules of the language, so what your agent writes reads cleanly | docs, https://docs.songco.de/ode/ |

## Install

Grok Build, Cursor, Codex, GitHub Copilot CLI, VS Code and Kimi Code:

```
npx plugins add Songcode-Dev/songcode-plugin-full
```

It finds the agents on your computer and adds the plugin to each. Add `--target codex` (or `cursor`, `grok`, `vscode`) for only one.

In VS Code you can also run **Chat: Install Plugin from Source** and paste `https://github.com/Songcode-Dev/songcode-plugin-full`.

For anything else that takes an MCP server, add the two addresses above.

**Claude** has its own version in [Claude's directory](https://claude.ai/plugins/id/de04efcf-b75f-4fb9-9be2-9f8abe2dbcbb%40anthropic-plugin-directory?via=directory), with the Studio Helper and the Ode spec. Add the Generator there as a custom connector with its address above.

## What you can ask

- "Make a warm late night house loop with organ stabs."
- "Write a full lo-fi song at 80 BPM with a muted trumpet lead."
- "Turn the bass down 3 dB and take the clap out of verse 2."
- "Explain the error on line 48."
- "Publish it and give me the MIDI."

## Accounts

You sign in with a Songcode account the first time your agent uses a server. It's free. On a free account your agent writes the songs itself, in Ode. With a [subscription](https://songco.de/pricing/), Songcode writes them.

## Links

- The plugin, with a song you can play: https://songco.de/plugin
- Docs: https://docs.songco.de/developers/mcp/ and https://docs.songco.de/developers/studio-helper/
- Privacy: https://songco.de/privacy#connections
- Terms: https://songco.de/terms
- Support: hello@songco.de

This repo is packed from Songcode's own code with each release, so please send ideas and bugs to https://songco.de/contact/ rather than as pull requests.
