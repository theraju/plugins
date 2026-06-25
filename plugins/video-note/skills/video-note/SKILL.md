---
name: video-note
description: Watch a video (URL or local path) and save a consistently-formatted markdown note — frontmatter + topics + sections — into your notes repo, update the README index, and commit + push. Builds on the watch plugin for download/frames/transcription.
argument-hint: "<video-url-or-path> [watch flags e.g. --start 1:00 --end 2:00]"
allowed-tools: Bash, Read, Write, Edit, Skill, AskUserQuestion
user-invocable: true
---

# /video-note — turn a video into a saved markdown note

This skill watches a video and writes a durable, structured markdown note about it into a
**notes repo** (a git repository you keep video learnings in), then commits and pushes. It
**delegates all video work to the `watch` skill** (download, frame extraction, captions/Whisper
transcription) and adds: a notes-repo target, a fixed note template, a README index, and git
sync.

> **Dependency:** the `watch` skill (plugin `watch`, marketplace `claude-video`, by
> bradautomates) must be installed. It is declared as a dependency of this plugin, so installing
> `video-note` pulls it in — provided the `claude-video` marketplace has been added. The first
> time `watch` runs it bootstraps itself (installs `ffmpeg`/`yt-dlp`, scaffolds
> `~/.config/watch/.env`, prompts for a Groq/OpenAI key). Do **not** reimplement any of that here.

## Step 0 — Resolve the notes repo (onboarding)

Notes are written into a configured notes repo recorded at `~/.config/video-note/config.json`:

```json
{ "repo_path": "/Users/you/Projects/video-knowledge", "remote": "https://github.com/you/video-knowledge", "visibility": "private" }
```

Read it:

```bash
CONFIG="$HOME/.config/video-note/config.json"
if [ -f "$CONFIG" ]; then
  python3 -c "import json,sys; d=json.load(open('$CONFIG')); print(d.get('repo_path',''))"
fi
```

- **If `repo_path` exists and `git -C "<repo_path>" rev-parse --show-toplevel` succeeds** → use it
  as `REPO`. Proceed to Step 1.
- **Otherwise, onboard** with `AskUserQuestion` — "Where should video notes be saved?":
  1. **Use an existing repo** → ask for its local path (default: the current directory's
     `git rev-parse --show-toplevel` if you're inside a repo). Validate it's a git repo.
  2. **Create a new notes repo** → confirm `gh auth status` works (if not, tell the user to run
     `! gh auth login` and stop). Ask for a name (default `video-knowledge`) and visibility
     (default private). Then:
     ```bash
     gh repo create "<name>" --<private|public> --clone --description "Video learnings" \
       && mv "<name>" "$HOME/Projects/<name>"   # or create directly under ~/Projects
     ```
     Use `$HOME/Projects/<name>` as the path (create the parent if needed).
  3. After either path, **persist the config**:
     ```bash
     mkdir -p "$HOME/.config/video-note"
     python3 - "$REPO" "$REMOTE" "$VIS" <<'PY'
import json,sys,os
p,remote,vis=sys.argv[1],sys.argv[2],sys.argv[3]
json.dump({"repo_path":p,"remote":remote,"visibility":vis},
          open(os.path.expanduser("~/.config/video-note/config.json"),"w"), indent=2)
PY
     chmod 600 "$HOME/.config/video-note/config.json"
     ```

Set `REPO` to the resolved absolute path for all later steps. If the user has no git remote
configured and doesn't want one, still write the note locally and **skip the push** (warn them).

## Step 1 — Parse the input

Separate the **video source** (first URL or path in `$ARGUMENTS`) from any **watch flags**
(`--start`, `--end`, `--max-frames`, `--resolution`, `--fps`, `--whisper`, `--no-whisper`). If no
source was given, ask for one.

## Step 2 — Watch the video (delegate to `watch`)

Invoke the **`watch:watch`** skill on the source, forwarding any watch flags. Let it run its full
pipeline: preflight → download → extract frames → transcript → **Read every frame**. After it
finishes you have, in context: the **frames** (images at `t=MM:SS`), the **transcript**, and the
report header (Title, Uploader, Duration, transcript source). You do **not** need watch's freeform
answer — once frames + transcript are in context, continue here to build the note.

Capture two things from watch's report for later:
- The metadata header (**Title**, **Uploader**, **Duration**, transcript source: captions/whisper).
- The final **working-dir** line (`_Work dir: \`<path>\` …_`) so you can delete it in Step 6.

For a long-video warning, note it in the synthesis (and the footer).

## Step 3 — Derive the filename

Slugify the video **title** into kebab-case at the repo root:

```bash
slugify() { echo "$1" | tr '[:upper:]' '[:lower:]' \
  | sed -E 's/[&/]+/-/g; s/[^a-z0-9]+/-/g; s/-+/-/g; s/^-|-$//g'; }
```

Append a short source qualifier when it helps disambiguate (e.g. `-yc-startup-school`). File path
is `"$REPO/<slug>.md"`. If it already exists, treat this as an **update** (overwrite the file and
the matching README row — do not create a duplicate).

## Step 4 — Synthesize the note

Write the note using **exactly this template** (keep the structure identical across all notes so
the corpus stays uniform and machine-parseable). Ground every claim in the frames and transcript;
cite timestamps where useful.

```markdown
---
title: <title>
source_url: <canonical url — strip &list=…&index=… → bare https://www.youtube.com/watch?v=ID>
channel: <uploader / channel>
speaker: <name + context, if identifiable from the video; else omit this line>
duration: "MM:SS"
date_watched: <YYYY-MM-DD, today's date>
type: <lecture | talk | tutorial | interview | demo | other>
topics:
  - <kebab-case topic>
references:
  - "<external work / book / blog / tool cited in the video>"
---

# <title>

> 📺 **Video:** [<title>](<canonical url>)
> Speaker: <name + context> · <N> min

<1–2 sentence framing of what the video is.>

## <Section per major theme>

<skimmable notes — bullets, **bold** key terms, grounded in frames + transcript. Use one H2 per
major theme; H3 for sub-points. Capture concrete takeaways, frameworks, numbers, and named
references rather than a verbatim recap.>

---

_Captured with the `watch` skill (frames + <captions|whisper>). <If the video is >10 min, add: Frame
sampling was sparse (~1 frame / Ns); brief on-screen details between frames may be missing.>_
```

Write it with the `Write` tool to `"$REPO/<slug>.md"`.

## Step 5 — Update the README index

Maintain a table in `"$REPO/README.md"` (create it if missing). Upsert **one row per note**, keyed
by filename; keep rows sorted by `date_watched` descending. Schema:

```markdown
# <repo name>

Distilled notes from videos — each file is self-contained for other projects to pull.
Add notes with `/video-note <url>` (video-note@theraju).

| Note | Source | Topics | Watched |
|------|--------|--------|---------|
| [<title>](<slug>.md) | [<host>](<canonical url>) | <topic, topic, topic> | <YYYY-MM-DD> |
```

Read the existing README, replace the row whose link targets `<slug>.md` if present, else insert in
date order, then write it back.

## Step 6 — Clean up

Delete the watch working directory captured in Step 2: `rm -rf "<work dir>"`.

## Step 7 — Commit and push

Stage **only** the note and the README (never anything else in the repo), commit, and push:

```bash
git -C "$REPO" add "<slug>.md" README.md
git -C "$REPO" commit -m "Add video note: <title>" -m "Co-Authored-By: Claude <noreply@anthropic.com>"
# first push on a fresh repo needs upstream:
git -C "$REPO" push 2>/dev/null || git -C "$REPO" push -u origin "$(git -C "$REPO" rev-parse --abbrev-ref HEAD)"
```

If there is no remote, skip the push and tell the user the note was committed locally only.

## Step 8 — Report

Tell the user: the file written (path), the topics tagged, and that it was committed/pushed (or
committed locally). Offer to re-run focused on a section (`--start/--end`) if it was a long video.

## Failure modes

- **`watch` not installed / dependency unresolved** → tell the user to add the upstream marketplace
  and reinstall: `claude plugin marketplace add bradautomates/claude-video`, then
  `claude plugin install video-note@theraju`. (Cross-marketplace dependencies only resolve once the
  dependency's marketplace is added.)
- **No transcript** (no captions + no Whisper key) → watch returns frames-only; write the note from
  frames and say so in the footer.
- **`gh` missing or unauthenticated during onboarding** → have the user create the repo manually and
  re-run, or run `! gh auth login`; don't block on it.
- **Not a git repo / no remote** → write + (optionally) commit locally; skip push; say so.

## Notes

- This skill writes to and pushes the configured notes repo from anywhere — it does not depend on
  your current working directory once onboarded.
- Token cost is dominated by the frames `watch` reads; see the watch skill's guidance for long
  videos (prefer `--start/--end` over a sparse full-video scan).
