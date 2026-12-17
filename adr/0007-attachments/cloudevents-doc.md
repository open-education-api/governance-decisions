# CloudEvents

For asynchronous operations in OEAPI, we use the CloudEvents standard to define the metadata of the event. CloudEvents is a protocol-agnostic standard that defines the metadata (context attributes) of events (or messages) and a place for the event data. It does not define the content of the event.

Besides the metadata, we also use the standards that define how CloudEvents can be expressed in JSON and HTTP messages.

For more information, see:
* [The CloudEvents website](https://cloudevents.io/)
* [JSON formatting of Cloud Events](https://github.com/cloudevents/spec/blob/main/cloudevents/formats/json-format.md)
* [HTTP protocol binding of Cloud Events](https://github.com/cloudevents/spec/blob/main/cloudevents/bindings/http-protocol-binding.md)

For HTTP binding, there are two modes: binary content mode and structured content mode. We use structured content mode (`Content-Type: application/cloudevents+json`), as this allows for direct forwarding of events without the need to read and translate HTTP headers.

For the OEAPI, we distinguish three types of events:
1. Thin events
2. Thick events
3. Feedback events

Thin and thick events are based on the same schema, which makes validation simpler: a thin event is the same event without `data` (and without the thick-only attributes). The proposal is to deliver both to the same webhook. Feedback events have their own schema and their own endpoint.

How events are delivered, and which endpoints and credentials are agreed out of band, is described in [delivery-and-registration.md](delivery-and-registration.md).

# Attributes common to all events

| Attribute       | Description | Required? |
| --------------- | ----------- | --------- |
| specversion     | Always `1.0` | Yes |
| id              | UUID for this event only. Created once per event and stored, so a redelivery carries the same `id`. Unique per `source` | Yes |
| source          | Identifier of the source system, including its environment and version. Mandatory. A URN, see [Source identifier](#source-identifier). It identifies a system, it is not a URL and is not meant to resolve, for example `urn:oeapi:source:example-university.fr:sis:prod:3.2` | Yes |
| type            | See below for the three families | Yes |
| subject         | The UUID of the entity the event is about | Yes |
| time            | Moment of occurrence, RFC 3339 in UTC with milliseconds, for example `2026-10-06T13:00:00.123Z` | Yes |
| payloadtype     | `thin`, `thick`. Feedback events always use `thick` | Yes |
| datacontenttype | Media type of `data`. `application/json` when omitted | No |

`payloadtype` is an OEAPI extension attribute. Extension attribute names are lowercase a-z/0-9 and at most 20 characters.

A receiver deduplicates on `source` + `id`.

## Source identifier

`source` is mandatory. It is a URN, deliberately not a URL: it identifies a system and is not meant to resolve, so nobody should expect it to be a working address. (`dataref` is the only attribute that is a URL.)

```
urn:oeapi:source:<schacHomeOrganization>:<system>:<environment>:<version>

urn:oeapi:source:example-university.fr:sis:prod:3.2
```

The segment `source` after `urn:oeapi:` is the type of the identifier, not the attribute name. It says what kind of thing the URN names, which keeps the identifier unambiguous where it is used outside the `source` attribute (subscriptions, registers, logs, `correlationsource`) and leaves room for other identifier kinds in the same namespace later.

| Component | Content |
| --- | --- |
| `schacHomeOrganization` | The SCHAC home organization of the institution: a lowercase DNS name (IDN in punycode), for example `example-university.fr` |
| `system` | Short token of `a-z`, `0-9` and `-`, for example `sis` |
| `environment` | One of `dev`, `test`, `acc`, `prod` (OTAP) |
| `version` | Version of the source system: `a-z`, `0-9`, `.` and `-`, no colon |

Rules:

- Components are separated by a single `:` and written in lowercase. Different spellings would otherwise identify the same source in two ways.
- **The identity of a source is the first three components after the prefix** (`schacHomeOrganization`, `system`, `environment`). The `version` is informational, so that an upgrade of the source system does not create a new source. Receivers deduplicate and match subscriptions on the identity, not on the complete string.
- A different environment is a different source, even when data is copied between environments.
- Pattern: `^urn:oeapi:source:[a-z0-9.-]+:[a-z0-9-]+:(dev|test|acc|prod):[a-z0-9.-]+$`

The namespace prefix `urn:oeapi:` is provisional until the namespace is registered, see the source URN issue.

## Why `time` is represented this way

`time` is an RFC 3339 timestamp in UTC with exactly three decimals, for example `2026-10-06T13:00:00.123Z`.

- **RFC 3339** is what the CloudEvents specification requires for `time`.
- **UTC with `Z`, no offsets.** Events from different systems and time zones compare and sort without conversion.
- **Milliseconds.** Thin events have no sequence number, so `time` is the only means to see which of several quick changes to the
  same entity is the latest. Whole seconds are too coarse for that.
- **A fixed number of decimals** makes the format easy to validate with a pattern and to parse.

Limits: `time` is not unique. Two events for the same entity with the same timestamp cannot be ordered by `time`. For thin events
this does not matter, because the receiver fetches the current state. For thick events it is a known limitation. Deduplication
therefore never uses `time`, only `source` + `id`.

# Thin Events

Thin events do not carry the payload of the data that has changed. They only 'signal' to the client that a certain entity has changed, which SHOULD lead to a query to retrieve the latest state of that entity.

An example of the CloudEvents metadata for a thin event is as follows:

```json
{
  "specversion": "1.0",
  "id": "0f8fad5b-d9cb-469f-a165-70867728950e",
  "source": "urn:oeapi:source:example-university.fr:sis:prod:3.2",
  "type": "eu.oeapi.programmes.updated.v1",
  "subject": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "time": "2026-10-06T13:00:00.123Z",
  "payloadtype": "thin",
  "dataref": "https://sis.example-university.fr/oeapi/v6/programmes/7c9e6679-7425-40de-944b-e07fc1f90ae7"
}
```

We see the following attributes:

| Attribute   | Description | Required? |
| ----------- | ----------- | --------- |
| type        | Type of entity that was altered. Always starts with `eu.oeapi.`, followed by the (plural) entity that was updated or deleted, then either `.updated` or `.deleted`, followed by a version number (`.v1`). The version number will only be updated in case of breaking changes. | Yes |
| payloadtype | This MUST be `thin` | Yes |
| dataref     | Not required. If it is used, it MUST point to a resolvable URL: an absolute URL from which the receiver can `GET` the entity. If it is not provided, the receiver builds the URL by other means (e.g. configuration files). | No |
| data        | MUST NOT be present | N/A |

## Fetching the entity

Thin events carry **no consumer information**, and neither does the `dataref`. When a receiver needs more than the core data, it decides itself which consumer information to request in the `GET`, based on its own needs. That choice SHOULD be configured by the receiver and is handled out of band. For example, a receiver that needs the `rio` consumer data requests it like this:

```
GET <dataref>
Accept: application/vnd.oeapi+json;version=6.1;consumer=rio;consumer-version=1.0
```

This keeps one thin event valid for every receiver. The source applies its access rules to the request, using the credentials of the receiver and the consumer that was requested.

The same `dataref` must work for every receiver, and a thin event never contains values that are specific to one consumer.

# Thick Events

Thick events contain the data of the changed entity. They are based on the same schema as thin events, with the following differences:

| Attribute   | Description | Required? |
| ----------- | ----------- | --------- |
| payloadtype | This MUST be `thick` | Yes |
| oeapiversion | OEAPI version the data follows, for example `6.1`. Same value as the `version` parameter of the `Accept` header | Yes |
| consumer    | OEAPI consumer the data is shaped for, for example `rio`. Same value as the `consumer` parameter of the `Accept` header. Absent means a core message without consumer block | No |
| consumerversion | Version of that consumer definition, for example `1.0`. Same value as the `consumer-version` parameter of the `Accept` header | Yes, when `consumer` is present |
| sequencenumber | Proposal. Our own attribute, inspired by the [CloudEvents Sequence extension](https://github.com/cloudevents/spec/blob/main/cloudevents/extensions/sequence.md) but not the same: the extension's `sequence` is a lexicographically ordered string, `sequencenumber` is an integer (JSON number, 0 to 2147483647) compared numerically. Position of the event in the ordered stream of events of the `source`, monotonically increasing. For the same `subject` (and `consumer`) a higher value is newer, so the receiver can ignore a thick event that arrives after a newer one. Gaps allowed | No |
| dataref     | MUST NOT be provided for thick events | N/A |
| data        | The nested data of the changed entity. `data` is the CloudEvents attribute for the event payload; in JSON format it is a member of the same JSON object | Yes |

A thick event may look like this:

```json
{
  "specversion": "1.0",
  "id": "e3b0c442-98fc-1c14-9bd5-02b2c3d479bc",
  "source": "urn:oeapi:source:example-university.fr:sis:prod:3.2",
  "type": "eu.oeapi.programmes.updated.v1",
  "subject": "123e4567-e89b-12d3-a456-426614174000",
  "time": "2026-10-06T13:00:00.123Z",
  "datacontenttype": "application/json",
  "payloadtype": "thick",
  "consumer": "rio",
  "consumerversion": "1.0",
  "oeapiversion": "6.1",
  "sequencenumber": 42,
  "data": {
    "programmeId": "123e4567-e89b-12d3-a456-426614174000",
    "programmeType": "programme",
    "primaryCode": { "codeType": "identifier", "code": "1234qwe12" },
    "name": [ { "language": "en-GB", "value": "Biology" } ]
  }
}
```

`subject` equals the identifier inside `data`.

## Why these are attributes

A broker, aggregator or routing service that receives thick events for several consumers on one endpoint must route each event to the
right receiver without looking inside `data` and without parsing a media type. That is why `oeapiversion`, `consumer` and
`consumerversion` are context attributes and not parameters of `datacontenttype`, which stays `application/json`. The values are
the same as the parameters of the OEAPI `Accept` header, so a receiver that fetches data itself and a receiver that gets a thick event use the same vocabulary. Thin events carry none of these attributes.
The attribute names are lowercase and at most 20 characters, as required for CloudEvents extension attributes. The decision and its
alternatives are in the issue on consumer metadata in thick events.

# Feedback Events

Feedback events are a special type of thick events. They communicate any type of 'feedback' (status messages, functional errors or technical errors) that are the result of an event. Feedback messages, their life cycle and what the source does with them are described separately in [this document](feedback-doc.md). Their `type` is the entity type suffixed with `.feedbackprovided` and a version, for example `eu.oeapi.programmes.feedbackprovided.v1`.

# Delivery

An event is delivered with an HTTP `POST` to the webhook the receiver registered. Thin and thick events go to the same webhook (proposal), feedback events go to the feedback endpoint of the source. The receiver answers `202 Accepted` (or `200 OK`) when it has accepted the event, `400` for an invalid event, `401` for failed authentication, `413` when the event is too large (keep events below 64 KB) and `429` when the sender must slow down. The sender retries on timeouts, `429` and `5xx` using the same `id` (at-least-once delivery). Authentication is OAuth 2.0 client credentials over TLS.
