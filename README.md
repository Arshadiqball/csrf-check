# csrf-check

People recording how a state-changing request is checked.

The check is synchronizer or double-submit.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/csrf-check
```

Manual:

```bash
cp -r skills/csrf-check ~/.claude/skills/csrf-check
```

## Command

```bash
python skills/csrf-check/scripts/check.py check skills/csrf-check/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
