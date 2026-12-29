# ledger-lift

**status:** idea · **language:** Python · **kind:** CLI · **effort:** M

## The problem

A year of spending is spread across bank and UPI statement exports that all look different —
HDFC, ICICI, SBI, Paytm, GPay — each with its own column names, date format and sign convention.
You cannot total them without a spreadsheet afternoon, so nobody does.

## Who it is for

Anyone doing their own budget or tax prep in a spreadsheet, freelancers reconciling, and the
person who downloads six CSVs every March and gives up.

## The obvious version

A spreadsheet macro, or a paid finance app that wants an account and your bank login.

## Why this is different

Local-only, no accounts, no upload. One adapter table per bank, dedupe across overlapping exports,
a running-balance check so a broken row is visible instead of silently wrong, and one output schema:
`date, amount, direction, payee, category, source`.

## Shape

```
ledger-lift merge statements/*.csv -o ledger.csv
```

## What it would take

~500 lines plus fixtures: the parsing is the work, the logic is small. Start with CSV/XLS exports;
PDF statements are a separate fight.

## Open questions

- PDFs at all, or CSV/XLS only for v1?
- Category rules: a small built-in set, or a user-editable `categories.toml`?
