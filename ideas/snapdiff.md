# snapdiff

**status:** idea · **language:** Bash · **kind:** CLI · **effort:** S

## The problem

"What ate my disk this week?" `ncdu` shows you *now*. It cannot tell you what grew.

## Who it is for

Anyone who wants a one-line answer to why the disk is fuller than last Sunday.

## The obvious version

A big monitoring stack, or remembering to run `du` every day and diffing by hand.

## Why this is different

One tiny script, coreutils only. `snapdiff take` writes a snapshot of directory sizes to a text
file; `snapdiff diff` shows what changed since, sorted by delta.

## Shape

```
snapdiff take            # ~/.snapdiff/2026-12-29.txt
snapdiff diff            # +1.2G  ~/Downloads
```

## What it would take

An evening: `du -d1`, `sort`, `awk`, a little care with permission errors and paths with spaces.

## Open questions

- Which directories to snapshot by default — home only, or a configurable list?
- How long to keep snapshots before pruning?
