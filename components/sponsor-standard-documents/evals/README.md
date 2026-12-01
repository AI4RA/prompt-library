# Evals — sponsor-standard-documents

## Structure

Each case lives under `cases/<case-slug>/` with:

- `metadata.yaml` — case identity, features exercised, and `validated_against_version`
- `input.md` — the input sent to the component
- `input-source.md` — where the input and the expected output come from
- `expected.json` — the expected output, conforming to `../schema.json`

Run artifacts go under `runs/` (gitignored).

## Validating `expected.json`

```
check-jsonschema --schemafile components/sponsor-standard-documents/schema.json \
  components/sponsor-standard-documents/evals/cases/*/expected.json
```

## Current cases

- `nsf/` — National Science Foundation standard documents, grounded in the Proposal & Award Policies & Procedures Guide.
