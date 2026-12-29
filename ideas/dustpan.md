# dustpan

**status:** idea · **language:** C · **kind:** CLI · **effort:** M

## The problem

Dev folders quietly eat the disk: `node_modules`, `.venv`, `__pycache__`, `target/`, `build/`,
`.gradle`, `~/.cache/pip`, model caches. `du` shows you a number, not which project is the culprit
or how stale it is.

## Who it is for

Anyone who has run out of disk mid-build and found 14 GB of `node_modules` from March.

## The obvious version

A disk cleaner that finds "large files" and has never heard of a virtualenv.

## Why this is different

It knows dev caches by name and pattern, reports reclaimable space *per project* with a
last-modified date, and does nothing by default — `--prune` is the only way it deletes anything,
and only the folders it knows.

## Shape

```
dustpan            # report, sorted by size
dustpan --prune    # ask before each project
```

## What it would take

One static binary, ~400 lines of C: a directory walk, a hash table of known cache names, a sorted
report. No dependencies, no config file.

## Open questions

- Windows and macOS paths, or Linux first?
- How aggressive should the known-cache list be? (symlinks, nested caches)
