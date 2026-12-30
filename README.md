# Fleasion Blox Strike audio config

This repository contains a shareable Fleasion replacement config for the Blox
Strike sound set. The config references audio files hosted in this repository
through jsDelivr; it does not contain machine-specific file paths.

## Use the config

1. Download `configs/bloxstrike-shareable.json` (or clone this repository).
2. Import or open that JSON in Fleasion using its config manager.
3. Keep the repository's `audio/` files published on the `main` branch so the
   CDN links remain available. Fleasion downloads each sound from its `cdn_url`.

The rules use Fleasion's CDN source mode. For example:

```json
{
  "name": "AK-47 CS2 Shoot 1",
  "replace_ids": [92989811154380],
  "mode": "cdn",
  "enabled": true,
  "cdn_url": "https://cdn.jsdelivr.net/gh/frowmanalt-lab/CS2-Audio-Files-for-Fleasion-Config@main/audio/ak47-01-8436247a2058.wav"
}
```

All 118 replacement rules are included, and the 112 distinct source audio
files are stored under `audio/`. The audio bytes are copied unchanged. To
create your own fork, update the repository name and branch in each `cdn_url`
to match your published files.