---
name: late-invoice-note
description: "Requires the invoice id from the invoice, allows one question, and blocks collection threats unless the policy already says them. Use when writing a payment reminder or a past-due note."
license: MIT
---

# Late invoice note

The note names the invoice id. One question. No threat the policy does not already contain.

This is for People nudging an unpaid invoice. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the invoice id and any policy sentence you are allowed to quote.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "invoice_id": "INV-104",
  "policy": "Payment is due in 15 days.",
  "note": "Hi, INV-104 is still open. Can you tell me when it will be paid?"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the note. The person sends it.

Ask: Ship it, or change it?
