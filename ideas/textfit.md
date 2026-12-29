# textfit

**status:** idea · **language:** HTML (one file) · **kind:** single page · **effort:** S

## The problem

Will this label fit the box? Badges, ticket stubs, UI buttons, signage, embroidery — people guess,
then print it and find out.

## Who it is for

Designers and makers sizing text into a fixed box, and anyone who has ever used a design tool
just to measure a word.

## The obvious version

Open a design tool, type it, drag a box, squint.

## Why this is different

Paste the text, set the box and the font, get a straight answer: does it fit, how many lines,
and the largest size that does fit (binary search over `canvas.measureText`). No install, no
account, works offline.

## Shape

One page: text field, width × height, font family/weight, result line and a preview box.

## What it would take

An evening. The only fiddly parts are line breaking and measuring kerning accurately.

## Open questions

- Non-Latin scripts and fonts the browser does not have?
- Should it also do letter-spacing and uppercase as toggles?
