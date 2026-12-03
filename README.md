# tip-pool

People splitting a recorded tip pool.

The shares sum to the pool.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/tip-pool
```

Manual:

```bash
cp -r skills/tip-pool ~/.claude/skills/tip-pool
```

## Command

```bash
python skills/tip-pool/scripts/check.py check skills/tip-pool/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
