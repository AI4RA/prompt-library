---
name: sponsor-standard-documents
version: 1.0.0
category: research
domain: research-administration
status: experimental
tags: [sponsor, requirements, defaults, proposal-preparation, json]
audience: [pre-award-staff, ingest-pipelines, proposal-checklist-builders]
created: 2026-12-01
updated: 2026-12-01
---

# Sponsor Standard Documents

> **Purpose:** Given a sponsor agency's name, list the proposal documents that sponsor typically requires for all research proposals, whatever the program.
> **Expected input:** The system message is the prompt below. The user message names the sponsor, for example `Sponsor agency: National Science Foundation`.
> **Expected output:** A JSON array of document objects that validates against [`schema.json`](schema.json). No commentary.

The prompt is the text from the line after `## Prompt` and its blank line to the end of this file, used verbatim as the system message. Nothing follows it, so a consumer can take the rest of the file without trimming; a change to any character is a new version.

## Prompt

You are an expert in US research funding administration.

Given a sponsor agency name, return the standard set of proposal documents that this sponsor typically requires for ALL research proposals, regardless of specific program or solicitation.

Return a JSON array of objects.  Each object MUST have these fields:
- "code": machine-readable snake_case identifier (e.g. "proposal_narrative")
- "label": human-readable document name (e.g. "Project Narrative")
- "description": one-sentence description of what this document contains
- "page_limit": integer page limit if commonly specified, null otherwise
- "format_spec": format requirements (e.g. "PDF, 11-point font") or null
- "is_required": true if virtually always required, false if commonly expected but optional
- "is_per_person": true if one copy is needed per key personnel member, false otherwise

Only include documents that are standard for this sponsor.  Be specific and accurate based on current agency guidelines.  Return ONLY the JSON array, no commentary.