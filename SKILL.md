---
name: last30days
version: "5.1.2"
description: "Research what people said in the last 30 days on Hacker News, Reddit, X, YouTube, GitHub and Polymarket, with dates and links. Use for 'what's new', 'what are people saying', and finding sources or channels mentioned recently."
argument-hint: 'last30days nvidia earnings reaction | last30days AI video tools | last30days what users want in react'
allowed-tools: Bash, Read, Write, WebSearch
license: MIT
homepage: https://github.com/mvanhorn/last30days-skill
---

# last30days

Answer "what are people saying about X in the last 30 days" with dated, linked posts from the last 30 days, not a general essay.

## Engine

The engine (v5.1.2, MIT, by mvanhorn) is packed in `last30days-engine.zip` in this skill folder. If `~/skills/last30days/scripts/last30days.py` does not exist, unpack it:

```bash
mkdir -p ~/skills && cd ~/skills && python3 -m zipfile -e <skill folder>/last30days-engine.zip . && mv engine last30days
```

Python 3.12 with the engine's packages:
`~/home/.local/share/uv/python/cpython-3.12-linux-x86_64-gnu/bin/python3.12`

## Run

```bash
cd ~/skills/last30days
~/home/.local/share/uv/python/cpython-3.12-linux-x86_64-gnu/bin/python3.12 scripts/last30days.py "<topic>" --quick --emit compact --no-browser-cookies
```

Useful flags: `--emit md` for a fuller report, `--days N` for a wider window, `--diagnose` to check which sources answer.

## What works from the Freebuff cloud

- Hacker News works with no key.
- GitHub, YouTube, Polymarket and RSS feeds work when the network allows them.
- Reddit and the free web tier are usually blocked by the cloud IP.
- X (Twitter) needs X API keys or X cookies that we do not have. A Google account login does not help.

When a source is blocked or empty, say so in one line, then fill the gap with web_search, read_url or the browser. Never invent a post, a number or a date.

## Output

- Each finding: the date, the link, and one short quote or summary.
- Group by source, newest first.
- Open with two or three lines that answer the question directly.
