# Snap Video — Watermark-Free Downloader

[中文](README.zh-CN.md) · **English**

**An open-source agent skill that rebuilds a watermark-free video downloader inside your own Muse.**

Paste a link from TikTok, YouTube, Facebook, Bilibili, Instagram, X, or Douyin — get the original video back, clean, with quality options up to 4K, delivered as an iPhone-ready MP4 (H.264 + AAC) that saves straight to the Photos library.

## Why a skill, not an app?

Most downloaders ask you to trust a random website with your links. This package works the other way around: it is a single `SKILL.md` specification that your own AI agent reads and uses to build the tool for you, inside your own account, with your own history. Nothing to install, no third-party downloader site, no account to create.

## How to use

1. Send your Muse the link to this repo — no file download needed.
2. Say: *"Read the skill in this link and build the watermark-free downloader for me."*
3. Your Muse builds a dedicated Space in your account, verifies it against a real public link, and hands it over ready to use.

## Features

- **Seven platforms** — TikTok, YouTube, Facebook, Bilibili, Instagram, X, and Douyin
- **Watermark-free originals** — the source video, not a screen recording
- **Quality picker** — choose your resolution, up to 4K
- **iPhone-ready output** — MP4 with H.264 video + AAC audio, saves straight to Photos
- **Download history** — every download is kept in a list for one-tap re-download
- **Honest errors** — failures report the real reason (private video, blocked platform, oversized file)
- **Bilingual UI** — English / 中文 switch built into the tool

## How it works

The skill in [`quanpingtai-qu-shuiyin/SKILL.md`](quanpingtai-qu-shuiyin/SKILL.md) is the complete build specification: interface, backend behavior, and hard rules. The backend runs on yt-dlp + ffmpeg, resolves public links server-side, transcodes to H.264 + AAC when needed, and self-heals if yt-dlp disappears from the runtime.

## Limitations

- Public videos only, 80MB max per download
- Short clips work best; long videos at high quality may need a lower quality setting
- Bilibili metadata resolves, but its CDN may block downloads from some server IPs
- Your copy starts with an empty history and runs under your own Muse account

## License

MIT — forks and reuse welcome; that is the point of publishing it as a skill.
