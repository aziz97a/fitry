# Fitry

A standalone Codex skill for making mixed-media documentaries. Fitry helps you choose what viewers should see at each point in the narration, from the original news footage to an animated map or a labeled reconstruction.

## Install

With Git installed, run this in PowerShell, macOS Terminal or a Linux shell.

```sh
git clone https://github.com/aziz97a/fitry.git "$HOME/.agents/skills/fitry"
```

Alternatively, download the [ZIP](https://github.com/aziz97a/fitry/archive/refs/heads/main.zip) and extract the folder as `~/.agents/skills/fitry`. Check that `SKILL.md` sits directly inside that folder. Open a new Codex conversation and mention `$fitry`.

## Try it

**Plan a film**

> Use $fitry to storyboard a 90-second documentary about why two neighboring cities have different time zones. Show me the map, archival images, source links and missing visuals before rendering.

**Edit around a voiceover**

> Use $fitry with the attached narration. Keep the original timing, show the evidence when each claim is made, and deliver a vertical MP4 with synchronized captions, a frame board and credits.

**Improve an existing cut**

> Use $fitry to review this rough cut. Find repeated shots and replace them with footage, photographs or sketches that add information. Keep the narration intact.

## How it works

Fitry guides Codex through research, storyboarding, editing and review. It favors original evidence, checks reuse terms for news and stock media, and labels illustrated reconstructions. The visual mix changes with the story.

The default format is 9:16 at 1080 × 1920. You can specify a different format, language, duration or review stage in your prompt. Edit [SKILL.md](SKILL.md) to change the defaults.

This repository contains instructions and Codex interface metadata. Media sourcing, image generation and rendering depend on the tools and permissions available in your session. Video export requires a compatible encoder such as FFmpeg. No footage, music or voice licenses are bundled.
