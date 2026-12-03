---
name: cookie-note
description: "Copies cookie statements from the cookie list. Use when writing a cookie note, a banner line, or a consent aside."
license: MIT
---

# Cookie note

Every statement is copied from the cookie list.

This is for People writing the line under a cookie banner. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the cookie list. Copy the statements.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "cookies": "The session cookie keeps you signed in. The stats cookie is optional.",
  "lines": [
    "The session cookie keeps you signed in",
    "The stats cookie is optional"
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the statements.

Ask: Ship it, or change it?
