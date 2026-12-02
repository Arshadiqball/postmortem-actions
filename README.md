# postmortem-actions

People closing an incident with be more careful.

Timeline times increase. Each action has a roster owner and a date. Be more careful is banned.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/postmortem-actions
```

Manual:

```bash
cp -r skills/postmortem-actions ~/.claude/skills/postmortem-actions
```

## Command

```bash
python skills/postmortem-actions/scripts/check.py check skills/postmortem-actions/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
