# namespace-allow

People placing a workload in a namespace that exists.

Every namespace is on the cluster list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/namespace-allow
```

Manual:

```bash
cp -r skills/namespace-allow ~/.claude/skills/namespace-allow
```

## Command

```bash
python skills/namespace-allow/scripts/check.py check skills/namespace-allow/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
