# Evals — rfa-document-requirement-changes

## Structure

Each case lives under `cases/<case-slug>/` with:

- `metadata.yaml` — case identity, features exercised, and `validated_against_version`
- `input.md` — the input sent to the component: the `sponsor_defaults_json` value and the announcement text
- `input-source.md` — where the input and the expected output come from
- `expected.json` — the expected output, conforming to `../schema.json`

Run artifacts go under `runs/` (gitignored).

## Validating `expected.json`

```
check-jsonschema --schemafile components/rfa-document-requirement-changes/schema.json \
  components/rfa-document-requirement-changes/evals/cases/*/expected.json
```

## Current cases

- `synthetic-instrumentation-program/` — an invented instrumentation announcement that raises the narrative page limit and adds an instrument inventory, a management plan and a letter of institutional commitment.
