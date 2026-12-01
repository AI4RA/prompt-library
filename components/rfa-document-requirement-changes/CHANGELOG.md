# Changelog — rfa-document-requirement-changes

All notable changes to this component. Versions follow semver. Because the prompt text is pinned by its SHA-256 downstream, any change to the prompt text, including whitespace, is at least a PATCH release; a change to the output fields is MAJOR.

The `schema.json` version is kept in lockstep with the component version.

## [1.0.0] — 2026-12-01

- Initial version: a prompt already in production use, published unchanged.
- Declares its one input, `sponsor_defaults_json`, substituted at the `{sponsor_defaults_json}` placeholder.
- `schema.json` describes the JSON array the prompt asks for.
- One synthetic eval case (`synthetic-instrumentation-program`).
