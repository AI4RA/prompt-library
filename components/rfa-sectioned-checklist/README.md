# RFA Sectioned Checklist

Turns the OCR text of a funding opportunity announcement (RFA, FOA, NOFO) into one JSON object: a two to three sentence summary and a list of sections, each holding typed items with parsed dates, numbers and booleans, so a system can both show the checklist and fill structured fields (deadlines, award floor and ceiling, opportunity number) from it.

**Current version:** 1.0.0
**Category:** extraction
**Domain:** research-administration
**Status:** experimental
**Manifestations:** prompt
**Output contract:** see [`schema.json`](schema.json)

## Inputs

- **System message:** the prompt in [`prompt.md`](prompt.md), verbatim.
- **User message:** the announcement's OCR markdown. A caller may clip very long documents to fit the model's context.

The prompt carries its own JSON layout, so the model needs no separate response schema. Run it at a low temperature (0.1) with room for a long answer (16k output tokens).

## Outputs

`summary` and `sections`. Each section has `section_key`, `section_label`, `section_type`, `summary_text` and `items`; each item has `item_key`, `item_label`, `item_value`, `item_detail`, `item_type`, `parsed_date`, `parsed_number`, `parsed_boolean` and `is_required`. See [`schema.json`](schema.json).

Callers should expect variant section keys (for example `important_dates_and_deadlines`) and occasional markdown fencing or reasoning blocks around the JSON, and strip them before parsing.

## Relationship to other components

| Component | Role |
| --- | --- |
| `rfa-checklist-extraction-udm` | A different design for the same task: field-level output with evidence. Comparing the two on one reference set is planned |
| `rfa-checklist-plain-prompt` | A plain-prompt checklist in Markdown for a person to read |
| `sponsor-standard-documents`, `rfa-document-requirement-changes` | The document requirements for the same announcement, asked separately |

## Evals

See [`evals/`](evals/). One synthetic case covers every section type the prompt names.

## Provenance

Published 2026-12-01 as an unchanged copy of a prompt already used in production by a research administration system, so that it is versioned, tested and evaluated with the other components. Version 1.0.0 is that text character for character.
