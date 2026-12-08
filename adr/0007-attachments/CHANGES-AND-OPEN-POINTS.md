# ADR 0007: changes made and points for the team (not meant for the repository)

Folder layout mirrors the repository: `adr/0007-async-messaging.md`, `adr/0007-attachments/*`, `adr/oeapi-6.0-*.yaml`.

## Fixes to the draft

| File | Fix |
| --- | --- |
| ADR | Broken link `007-attachments` corrected to `0007-attachments`. "Webhooks are an OpenAPI extension" corrected (native in OpenAPI 3.1). Hidden "AI suggestion" and commented Consequences removed (the Consequences are now written per option). Decision left open |
| ADR | Added the feedback requirement, the common wire format, diagram references and the shared-schema mitigation for the "double specification" drawback |
| cloudevents-doc | Invalid thick example JSON repaired (double braces). Invisible zero-width characters removed. `data` described correctly as a CloudEvents attribute. `time` defined as RFC 3339 UTC with milliseconds. Feedback type gets a version suffix like the other types. Fetching section with the `Accept` header, delivery section with response codes |
| feedback-doc | `STATUS_UPDATE` etc. made lowercase like the messages. Invalid sample JSON repaired (trailing commas). Sample `id` no longer equals `correlationid`. `source` example `urn://duo.nl/...` replaced by an https identifier. Old attribute name `feedbackoneventid` replaced by `correlationid`/`correlationsource`. `correlationsource` required only when `correlationid` is present (table and YAML were inconsistent). Added: why feedback matters, life cycle, actions at the source, endpoint registration, correlation through an intermediary, privacy |
| webhooks yaml | Non-breaking hyphens (U+2011) in version and descriptions replaced by ASCII. Patterns for `type` and `time`, `const` for `specversion` and `payloadtype`, `data` forbidden on thin and `dataref` forbidden on thick events, `subject` as uuid. Feedback rules (messages required for status_update/rejected, no critical in status_update/processed, correlation pair). Responses 202, 400, 401, 413, 429 next to 200, problem details, OAuth 2.0 client credentials. Operation ids, summaries, tags |
| asyncapi yaml | Rewritten as AsyncAPI 3.1.0. `subject` no longer holds the type list, `payload` renamed `payloadtype` via the shared schema, plural entity names. Server direction corrected (receiver webhook and source feedback, addresses registered out of band). Operations `send` and `receive`, feedback channel added. Schemas are referenced from the OpenAPI file instead of copied |

## Terminology

"Receiver" is the party that receives events. "Consumer" is only the OEAPI consumer definition (a type of message, for example `rio`). One receiver can receive several consumers. "Consumer-specific data" keeps its wording, since it refers to the type of message.

## Checked

- The OpenAPI file validates (openapi-spec-validator). The AsyncAPI file validates with the AsyncAPI CLI.
- All JSON examples in the documents and both YAML files validate against the schemas. Negative cases are rejected (thin with `data`, thick with `dataref`, time without milliseconds, wrong type, feedback without messages or with a critical message in `processed`, correlation without source).
- All 7 Mermaid diagrams parse. They were not rendered visually, so look at them once in GitHub.

## Differences from our own findings, left as in the draft on purpose

1. Separate webhooks for thin and thick events, plus a separate feedback webhook. Our findings proposed one webhook for all events. It was decided to keep thin and thick separate. AsyncAPI mirrors this with separate channels and operations.
2. Explicit `payloadtype` attribute, kept. Thin versus thick can also be derived from the presence of `data`.
3. Only `updated` and `deleted` verbs, no `created`.
4. `dataref` example now uses `/oeapi/v6/` (no minor version in the path, since the version goes in the `Accept` header). The draft had `/OEAPI/v6.1/`.
5. Thick events carry a plain Course or Programme. Consumer-specific projections (per-consumer events) are not modelled yet.
6. `source` format is still "under debate" in the text. The examples use the domain-based form.

## Open points

- AsyncAPI 3.x has no standard schema format value for OpenAPI 3.1 schemas. The file references the OpenAPI schemas directly, which validates, but code generators may need checking.
- HTTP is a thin fit for AsyncAPI (channel `address: null`, endpoints through server variables). Acceptable for now, but part of the weighing in the decision.
- Response `200` and `202` are both documented. The team should settle on one.
- Correlation when an intermediary produces a new event per receiver (see feedback-doc).
- Whether feedback goes to the source directly or through the intermediary.
- Whether Zudoku and the specification build handle the `webhooks` section.
- Version number of OEAPI (entity) in thick event?
- Sequences for thick events

