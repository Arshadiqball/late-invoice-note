# late-invoice-note

People nudging an unpaid invoice.

The note names the invoice id. One question. No threat the policy does not already contain.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/late-invoice-note
```

Manual:

```bash
cp -r skills/late-invoice-note ~/.claude/skills/late-invoice-note
```

## Command

```bash
python skills/late-invoice-note/scripts/check.py check skills/late-invoice-note/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
