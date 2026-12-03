---
name: tip-pool
description: "The shares sum to the pool total. Use when writing a tip pool, a split, or a shift payout."
license: MIT
---

# Tip pool

The shares sum to the pool.

This is for People splitting a recorded tip pool. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

List each share and the pool total.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "lines": [
    {
      "name": "Sam",
      "amount": 30
    },
    {
      "name": "Nia",
      "amount": 30
    }
  ],
  "total": 60
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the shares and the total.

Ask: Ship it, or change it?
