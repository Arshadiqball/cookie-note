# cookie-note

People writing the line under a cookie banner.

Every statement is copied from the cookie list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/cookie-note
```

Manual:

```bash
cp -r skills/cookie-note ~/.claude/skills/cookie-note
```

## Command

```bash
python skills/cookie-note/scripts/check.py check skills/cookie-note/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
