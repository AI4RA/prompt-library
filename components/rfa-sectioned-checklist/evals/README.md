# Evals — rfa-sectioned-checklist

## Structure

Each case lives under `cases/<case-slug>/` with:

- `metadata.yaml` — case identity, features exercised, and `validated_against_version`
- `input.md` — the input sent to the component
- `input-source.md` — where the input and the expected output come from
- `expected.json` — the expected output, conforming to `../schema.json`

Run artifacts go under `runs/` (gitignored).

## Validating `expected.json`

```
check-jsonschema --schemafile components/rfa-sectioned-checklist/schema.json \
  components/rfa-sectioned-checklist/evals/cases/*/expected.json
```

## Current cases

- `synthetic-foundation-program/` — a short, invented foundation announcement with dates, eligibility, award amounts, required and optional components, budget rules, submission details and a special requirement.
