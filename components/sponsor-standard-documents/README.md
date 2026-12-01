# Sponsor Standard Documents

Given a sponsor agency's name, lists the proposal documents that sponsor typically requires for all research proposals, whatever the program: a code, a label, a one-sentence description, the page limit, the format, and whether each is required and needed once per key person. It is the first of two passes; [`rfa-document-requirement-changes`](../rfa-document-requirement-changes/) is the second.

**Current version:** 1.0.0
**Category:** research
**Domain:** research-administration
**Status:** experimental
**Manifestations:** prompt
**Output contract:** see [`schema.json`](schema.json)

## Inputs

- **System message:** the prompt in [`prompt.md`](prompt.md), verbatim.
- **User message:** `Sponsor agency: <name>`.

Run it at a low temperature (0.1).

## Outputs

A JSON array. Each object has `code`, `label`, `description`, `page_limit`, `format_spec`, `is_required` and `is_per_person`. The `code` is free text: callers map it to their own document types.

## Relationship to other components

| Component | Role |
| --- | --- |
| `sponsor-doc-defaults-udm` | The same question with a fixed code vocabulary, conditional requirements and an explicit unknown-sponsor rule. Kept separate so the two can be compared on one reference set |
| `rfa-document-requirement-changes` (next pass) | Takes this output as `{sponsor_defaults_json}` with an announcement's text, and returns what the announcement changes or adds |

## Evals

See [`evals/`](evals/). One case: the National Science Foundation.

## Provenance

Published 2026-12-01 as an unchanged copy of a prompt already used in production by a research administration system, so that it is versioned, tested and evaluated with the other components. Version 1.0.0 is that text character for character.
