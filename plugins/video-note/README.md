# video-note

Watch a video and save a **consistently-formatted markdown note** into your notes repo — then
commit and push. One command turns a YouTube/Vimeo/TikTok/local video into a durable, structured
note (YAML frontmatter + topics + sections) that other projects can selectively pull.

```
/video-note https://www.youtube.com/watch?v=MT4Ig2uqjTc
```

→ watches the video → synthesizes notes → writes `how-to-talk-to-users-….md` into your notes repo
→ updates the README index → commits + pushes.

## Built on `claude-video` / `watch` — credit

This plugin stands on the excellent **[`claude-video`](https://github.com/bradautomates/claude-video)**
work by **Bradley Bonanno ([bradautomates](https://github.com/bradautomates))**, MIT-licensed.
`video-note` does **not** reimplement any video handling — it delegates all downloading, frame
extraction, and caption/Whisper transcription to bradautomates' `watch` skill, and relies on its
first-run bootstrap (installing `ffmpeg`/`yt-dlp` and configuring a transcription key). All
`video-note` adds on top is: a notes-repo target, a fixed note template, a README index, and git
sync. Huge thanks to bradautomates. 🙏

## Install

`video-note` depends on the `watch` plugin, which lives in a **different** marketplace
(`claude-video`). Cross-marketplace dependencies only resolve once that marketplace has been added,
so install is two steps:

```
# 1) add the upstream marketplace that provides the watch dependency
/plugin marketplace add bradautomates/claude-video

# 2) add this marketplace and install video-note (pulls in watch automatically)
/plugin marketplace add theraju/plugins
/plugin install video-note@theraju
```

On first use, the bundled `watch` dependency walks you through its own setup (ffmpeg/yt-dlp + a
Groq or OpenAI key for transcription). YouTube videos with native captions don't strictly need a key.

## First run — pick your notes repo

The first time you run `/video-note`, it asks where notes should be saved and remembers your choice
in `~/.config/video-note/config.json`:

- **Use an existing repo** — point it at a local git repo you already keep notes in, or
- **Create a new one** — it runs `gh repo create` (needs `gh auth login`) and clones it for you.

After that, `/video-note` writes to that repo from anywhere.

## What it produces

Each note is a standalone markdown file with frontmatter for machine selection:

```yaml
---
title: How to Talk to Users
source_url: https://www.youtube.com/watch?v=MT4Ig2uqjTc
channel: Y Combinator — Startup School
duration: "31:13"
date_watched: 2026-06-25
type: lecture
topics: [user-interviews, customer-discovery, product-market-fit]
references: ["The Mom Test — Rob Fitzpatrick"]
---
```

…followed by a skimmable, sectioned summary grounded in the video's frames and transcript. A
`README.md` index table in your notes repo is kept up to date with one row per note.

## Heads up — it commits and pushes

By default `video-note` stages **only** the new note and the README, commits them, and pushes to
your notes repo's remote. If there's no remote, it commits locally and tells you.

## Usage

```
/video-note <video-url-or-path> [watch flags]
```

- `--start 2:15 --end 2:45` — focus on a section (denser frames). Great for videos over ~10 min.
- Other `watch` flags (`--max-frames`, `--resolution`, `--fps`, `--whisper`, `--no-whisper`) pass
  straight through.

## Tips

**Long videos → re-run focused on a section.** Frame coverage scales inversely with length: a
full-video pass caps at ~80 frames, so a 30-, 60-, or 99-minute talk/podcast samples only ~1 frame
every 20–75s. The transcript is still complete, but on-screen detail (slides, demos, diagrams)
between frames can be missed. When you want a particular part captured precisely, re-run focused on
that range for a much denser pass:

```
/video-note <url> --start 12:00 --end 18:30
```

The transcript is auto-filtered to the same window, and frame timestamps stay on the real video
timeline. Use this for any specific moment ("the part about pricing", "the live demo") or whenever a
full-video note felt thin in one region.

## License

MIT — see [LICENSE](./LICENSE). The `watch` dependency is MIT © Bradley Bonanno.
