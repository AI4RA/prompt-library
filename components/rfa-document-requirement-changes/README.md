# RFA Document Requirement Changes

Given a funding opportunity announcement's text and the sponsor's standard documents, lists the documents the announcement modifies (a different page limit, format or description) and the documents it adds. It is the second of two passes; [`sponsor-standard-documents`](../sponsor-standard-documents/) is the first.

**Current version:** 1.0.0
**Category:** extraction
**Domain:** research-administration
**Status:** experimental
**Manifestations:** prompt
**Output contract:** see [`schema.json`](schema.json)

## Inputs

- **`sponsor_defaults_json`** — the sponsor's standard documents as a JSON array, each with `code`, `label`, `page_limit`, `description` and `is_required`. The caller replaces the literal `{sponsor_defaults_json}` in the prompt text with it. The placeholder is part of the versioned text, so the prompt's SHA-256 is taken before substitution.
- **System message:** the prompt in [`prompt.md`](prompt.md) after that substitution.
- **User message:** the announcement's text, for example `RFA document text:` and a blank line before it.

Run it at a low temperature (0.1).

## Outputs

A JSON array; empty when the announcement neither modifies nor adds a document. Each object has the [`sponsor-standard-documents`](../sponsor-standard-documents/) fields plus `modifies_default` (the code of the standard document it changes, or null for a new document) and `source_text` (the announcement's words). The caller merges modifications onto the standard documents by code.

## Relationship to other components

| Component | Role |
| --- | --- |
| `sponsor-standard-documents` (previous pass) | Produces `sponsor_defaults_json` |
| `solicitation-doc-modifications-udm` | The same question with a fixed code vocabulary. Kept separate so the two can be compared on one reference set |

## Evals

See [`evals/`](evals/). One synthetic case with a modified page limit and three added documents.

## Provenance

Published 2026-12-01 as an unchanged copy of a prompt already used in production by a research administration system, so that it is versioned, tested and evaluated with the other components. Version 1.0.0 is that text character for character.
