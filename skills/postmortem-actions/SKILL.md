---
name: postmortem-actions
description: "Actions have an owner and a date, times are ordered, and be more careful is banned. Use when writing a postmortem or a corrective action list."
license: MIT
---

# Postmortem actions

Timeline times increase. Each action has a roster owner and a date. Be more careful is banned.

This is for People closing an incident with be more careful. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the roster and the times you have.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "roster": [
    "Sam"
  ],
  "timeline": [
    {
      "at": "10:00",
      "text": "Alert."
    },
    {
      "at": "10:30",
      "text": "Fixed."
    }
  ],
  "actions": [
    {
      "action": "Add a total-mismatch alert",
      "owner": "Sam",
      "due": "2026-04-10"
    }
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

Show the actions. A vague line does not ship.

Ask: Ship it, or change it?
