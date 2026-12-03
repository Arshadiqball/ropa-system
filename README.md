# ropa-system

People naming systems in a record of processing.

Every system is on the inventory.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/ropa-system
```

Manual:

```bash
cp -r skills/ropa-system ~/.claude/skills/ropa-system
```

## Command

```bash
python skills/ropa-system/scripts/check.py check skills/ropa-system/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
