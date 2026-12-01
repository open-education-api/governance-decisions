# How do thick events say which consumer (and version) their data is for?

**Labels:** `m2m`, `cloudevents`, `decision-needed`, `adr-0007`

## Context

Thick events carry the entity in `data`. Different receivers (for example RIO and eduXchange) need different projections of the same entity: the core OEAPI
data plus the block of their consumer definition, and for some consumers other mandatory fields. The source (or an
intermediary) therefore produces one thick event per receiver and consumer.

Terminology: a *receiver* is the party that receives events. A *consumer* is the OEAPI consumer definition (for example
`rio`), a type of message. One receiver can receive events for several consumers.

A receiver, or a party handling the event on the way, needs to know **which kind of message it is looking at**:

- for which consumer, and for which version of that consumer's definition,
- for which OEAPI version,
- or whether it is a plain core message without a consumer.

Today this can only be derived by inspecting `data`, which is fragile and expensive. For thin events the question
does not arise: the consumer (type), consumer version and OEAPI version follow from the subscription and are sent in
the `Accept` header when the entity is fetched:

```
Accept: application/vnd.oeapi+json;version=6.1;consumer=rio;consumer-version=1.0
```

The question is where this metadata goes in a **thick** event.

## Options

### A. Parameters on `datacontenttype`

`datacontenttype` is the CloudEvents attribute for the media type of `data`. Use the OEAPI media type with the
same parameters as the `Accept` header:

```json
{
  "specversion": "1.0",
  "id": "c9bf9e57-1685-4c89-bafb-ff5af830be8a",
  "source": "https://example-university.fr/sis/prod",
  "type": "eu.oeapi.programmes.updated.v1",
  "subject": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "time": "2026-10-06T13:00:00.123Z",
  "payloadtype": "thick",
  "datacontenttype": "application/vnd.oeapi+json;version=6.1;consumer=rio;consumer-version=1.0",
  "data": { }
}
```

A core message without consumer: `application/vnd.oeapi+json;version=6.1`.

**Pros**

- No new attributes. Uses a standard CloudEvents attribute for what it is meant for.
- The same vocabulary is used to fetch a thin event and to receive a thick one.
- Consumer, consumer version and OEAPI version travel together in one value, so they cannot drift apart.
- "No consumer" is directly visible: the `consumer` parameter is absent.
- The media type ends in `+json`, so the CloudEvents JSON format still treats `data` as JSON.

**Cons**

- The value must be parsed as a media type with parameters. This is standard, but it is more than reading an attribute.
- Routing, filtering and subscription tooling for CloudEvents mostly works on attribute values, not on media-type
  parameters. An exact match on `datacontenttype` will not work, a prefix or parse is needed.
- The parameter set of the OEAPI media type (`version`, `consumer`, `consumer-version`) becomes part of the event contract.
- In binary HTTP mode (not used here) it ends up in the `Content-Type` header, which is fine, but any tooling that
  rewrites that header must keep the parameters.

### B. Explicit extension attributes

Add attributes such as `consumer`, `consumerversion` and possibly `oeapiversion`, with `datacontenttype: application/json`:

```json
{
  "...": "...",
  "payloadtype": "thick",
  "consumer": "rio",
  "consumerversion": "1.0",
  "oeapiversion": "6.1",
  "datacontenttype": "application/json",
  "data": { }
}
```

**Pros**

- Explicit and trivial to read, log, filter and route on. No parsing.
- Easy to validate in the schema (for example an enum of known consumers).
- Works with attribute-based filtering in brokers and CloudEvents SDKs.

**Cons**

- Up to three more extension attributes that every receiver must know. Names must be lowercase a-z/0-9 and at most 20 characters
  (`consumerversion` is 15, `oeapiversion` is 12).
- Consumer and version information then exists in two vocabularies: the attributes in events and the `Accept` header parameters
  when fetching. They must be kept consistent.
- Attributes are visible to every party that handles the event, and context attributes must not carry sensitive data
  (consumer keys are not sensitive, but this is a rule to keep in mind).
- "No consumer" is expressed by the absence of the attribute, which is easy to miss.

### C. `dataschema` (not recommended as the carrier)

A URI such as `https://contracts.example.org/oeapi/consumers/rio/v1/programme` can describe the consumer-specific
schema. CloudEvents treats the URI as opaque, so the consumer cannot be read from it without a convention, and a message
without consumer has no obvious value. It can still be added for validation, next to A or B, but it should not
identify the consumer.

### D. Combination (A and a single `consumer` attribute)

`datacontenttype` carries the full description and one optional `consumer` attribute is added for routing only.
This gives easy filtering, at the cost of stating the consumer twice. A rule is needed that they must agree.

## Summary

| Aspect | A. `datacontenttype` parameters | B. Extension attributes | C. `dataschema` | D. Both |
| --- | --- | --- | --- | --- |
| New attributes | 0 | 2 to 3 | 0 | 1 |
| Direct reading without parsing | No, media-type parsing | Yes | No | Consumer yes, rest no |
| Same vocabulary as the `Accept` header | Yes | No | No | Partly |
| "No consumer" visible | Yes | By absence | Unclear | Yes |
| Attribute-based filtering | Weak | Strong | Weak | Strong for consumer |
| Risk of inconsistent values | Low | Medium | Low | Medium |

## Questions for the TWG

1. Does a receiver (or intermediary) need to read the consumer without parsing a media type? If yes, B or D.
2. Do we want the event vocabulary to be the same as the `Accept` header vocabulary? If yes, A.
3. Do plain core thick events (no consumer) exist, or does every thick event have a consumer?
4. Do we need the OEAPI version in the event, or is it implied by the contract and the subscription?
5. Do intermediaries (such as SURFeduhub) route thick events by consumer from the event itself, or from their own subscription records?
6. Is the `application/vnd.oeapi+json` media type with `consumer` parameters formally defined somewhere we can reference?

## Proposal (for discussion)

Start with **A**: one value, same vocabulary as the `Accept` header, no new attributes. Move to **D** (add one optional
`consumer` attribute) if routing on the event itself turns out to be needed. Thin events keep carrying none of this.

## Impact on the example files

- `oeapi-6.0-with-webhooks.yaml`: the `datacontenttype` of the thick event changes from `const: application/json` to a pattern for
  the OEAPI media type (A), or stays and gains attributes (B).
- `cloudevents-doc.md`: the thick event example and attribute table.
- Example thick messages for each consumer.
