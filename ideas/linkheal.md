# linkheal

**status:** idea · **language:** Rust · **kind:** CLI · **effort:** M

## The problem

Notes rot. A Markdown vault or a bookmarks export from 2021 is full of dead links, and nobody
re-checks a thousand URLs by hand.

## Who it is for

Anyone with a few years of notes (Obsidian, a wiki, a static site) who would rather heal the links
than read a list of them.

## The obvious version

A link checker that prints "404" and leaves you to do the archiving.

## Why this is different

It closes the loop: check → ask the Wayback Machine to archive the ones still alive → rewrite the
dead ones to their archive URL, in place, with a `--dry-run` diff first.

## Shape

```
linkheal ~/notes --dry-run
linkheal ~/notes --heal
```

## What it would take

`reqwest` + `rayon` + a small Markdown link scanner. The slow part is being polite to two remote
services: rate-limit, cache results, never rewrite a link without a confirmed snapshot.

## Open questions

- Only Markdown, or an HTML bookmarks export too?
- What to do with links that were never archived — flag, comment out, or leave?
