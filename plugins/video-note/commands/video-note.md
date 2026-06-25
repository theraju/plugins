---
description: Watch a video and save a structured markdown note to your notes repo, then commit + push.
argument-hint: "<video-url-or-path> [watch flags e.g. --start 1:00 --end 2:00]"
allowed-tools: [Bash, Read, Write, Edit, Skill, AskUserQuestion]
---

Invoke the `video-note` skill (defined in skills/video-note/SKILL.md) with the user's arguments: $ARGUMENTS

Follow the skill's full pipeline: resolve the notes repo (onboarding on first run) → watch the
video via the `watch:watch` skill → synthesize a structured markdown note from the frames and
transcript → save it with a derived filename → update the README index → commit and push.

If the user provided no arguments, ask them for a video URL or local path before proceeding.
