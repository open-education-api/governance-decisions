---
title: Protocol for async CloudEvent messages
adr: 0007
status: Accepted
date: 2026-11-26
decision-makers:
  - Technical Working Group
consulted:
informed:
---

# Which protocol will be used to communicate CloudEvent OEAPI messages?

## Status: Accepted

## Context

The Open Education API is initially designed as an OpenAPI (REST) protocol, using synchronous requests from clients to server to retrieve information from an educational institution. However, there are also valid use cases for asynchronous communication, where changes in data are actively pushed towards the client / receiver.

It has been decided that these messages will be communicated by use of CloudEvents. The specifications of these CloudEvents messages [are documented separately](0007-attachments/cloudevents-doc.md). The same goes for the [feedback mechanism](0007-attachments/feedback-doc.md) and for [delivery and registration of endpoints](0007-attachments/delivery-and-registration.md).

CloudEvents are an abstract definition of the metadata of an event, they need to be implemented in a particular protocol. This ADR is made to establish in which protocol the CloudEvents will be expressed in the context of OEAPI.

Further requirements are:

* Although we do not support publish/subscribe patterns yet, we may want to grow towards such a model in the future. The protocol should support this or provide an easy migration path.
* Providing the endpoint at the side of the receiver/client where the message can be sent to, is considered to be out of scope of the API contract. This is configured through other means (see [registration](0007-attachments/delivery-and-registration.md#1-what-is-agreed-out-of-band)).
* The specification we choose should support easy code generation and verification.
* **Feedback:** the receiver must be able to report the processing result of an event back to the source. Without it the source only knows that an event was delivered, not whether it was accepted. This makes visible where messages were not accepted, which leads to action points for the source (improve the data, resend the message). The feedback endpoint of the source is also registered out of band. See the [feedback document](0007-attachments/feedback-doc.md).

## Terminology

* **Receiver:** the party that receives events (for example RIO or eduXchange, directly or via an intermediary such as a routing service).
* **Consumer:** the OEAPI consumer definition (for example `rio`) that shapes the data and the extra attributes of a message. It is a type of message, not a party. One receiver can receive events for several consumers.

## What both options have in common

Whatever the choice, on the wire the sender does an HTTP `POST` of an `application/cloudevents+json` document to a URL the receiver registered. The CloudEvents attributes, the thin/thick/feedback event types and the feedback flow are identical. The options differ in the contract format, the tooling, and the growth path. The diagrams in [delivery-and-registration.md](0007-attachments/delivery-and-registration.md) show:

1. the out-of-band registration of endpoints and credentials,
2. the contract layers of both options on top of shared schemas,
3. the runtime flow including retries and feedback (identical for both),
4. the growth path from HTTP webhooks to brokers,
5. the role of an intermediary such as a broker, aggregator or routing service.

In short:

```mermaid
flowchart LR
    REG[Out of band registration<br/>URLs, event types, credentials] --> SRC
    SRC[Source] -->|1. thin or thick event| CON[Receiver]
    CON -->|2. GET dataref, thin only| SRC
    CON -->|3. feedback event| SRC
```

Example files for both options are next to this ADR: [oeapi-6.0-with-webhooks.yaml](oeapi-6.0-with-webhooks.yaml) and [oeapi-6.0-asyncapi.yaml](oeapi-6.0-asyncapi.yaml). The AsyncAPI file references all schemas from the OpenAPI file, so both share one definition.

## Design points agreed in the working group

These hold for both options below:

* **Thin and thick events are based on the same schema.** This makes validation simpler: a thin event is the same event without `data` and without the thick-only attributes. The `payloadtype` attribute (`thin` or `thick`) stays in the event and must match the presence of `data`.
* **Proposal (to be confirmed): one webhook for thin and thick events, and one for feedback events.** The earlier agreement was a webhook per event type, with validation as one of the reasons. With one shared schema that argument largely falls away, because one webhook validates thin and thick events against one schema. The alternative is to keep separate webhooks for thin and thick events, both based on the same schema.
* **Feedback events have their own webhook (or channel).** They flow in the opposite direction (receiver to source) and have a different receiver, endpoint, credentials and schema.
* **Thin events carry no consumer information.** When a receiver needs more than the core data, it decides itself which consumer information to request in the `GET` (the `Accept` header). That is configured by the receiver, out of band. `dataref` is not required for thin events, but if it is used it MUST point to a resolvable URL.
* **No webhook per consumer.** The consumer a thick event is shaped for is carried in the event (`consumer`, `consumerversion`, `oeapiversion`, proposal in the issue on consumer metadata in thick events, to be linked once raised), so one thick webhook serves all consumers.
* **Only HTTP bindings are in scope for now.**

## Considered options

### Option 1: OpenAPI With Webhooks

OpenAPI already defines the synchronous REST contract for OEAPI. Webhooks are a native part of OpenAPI 3.1 (the top-level `webhooks` field) that allow a server to *POST* a CloudEvent to a receiver-provided URL when a specific event occurs.

Because CloudEvents already describes the type of entity and the type of operation (updated/deleted), only a small number of webhooks is needed: one for events (thin and thick, based on the same schema) and one for feedback events. Whether thin and thick events get separate webhooks is still being discussed. Existing definitions of content types (e.g. course or programme) can be reused.

**Advantages:**

* **Single source of truth** - The entire API surface (both request/response and event contracts) is described in one OpenAPI document, simplifying documentation, versioning and governance.
* **Tooling support** - Existing OpenAPI tooling understands the `webhooks` keyword. Support for generating code for webhook receivers differs per generator and needs to be checked.
* **Smooth migration path** - Clients that only need synchronous calls can ignore the webhook definitions, while future publish/subscribe features can be added by extending the same document.
* **Validation** - The OpenAPI schema can be used to validate the payload of the CloudEvent (`data`) as it is sent, ensuring consistency with the existing resource models.
* **Fits the Edukoppeling contract register** for the webhook part of a contract.

**Disadvantages:**

* **Limited async semantics** - Webhooks are a push-only mechanism; they do not natively support subscription management, message filtering or durable queues. Implementations must handle retries and dead-letter handling manually.
* **Receiver readiness** - The receiver must expose an HTTP endpoint that is reachable by the sender, which may not be feasible for all clients (e.g. mobile apps behind NAT). Additional deployment concerns (TLS, auth) are required.
* **No standard Pub/Sub integration** - While OpenAPI can describe the webhook, it does not provide a native abstraction for broker-based publish/subscribe systems (Kafka, MQTT, etc.).

### Option 2: AsyncAPI

AsyncAPI is a specification purpose-built for event-driven architectures. It describes how CloudEvents are transmitted over a transport protocol (HTTP, AMQP, MQTT, ...) and includes rich metadata for channels, servers, message bindings and security. The example uses AsyncAPI 3.1.

**Advantages:**

* **Designed for async** - Provides first-class concepts such as `servers`, `channels`, `operations` (`send` / `receive`) and message bindings, making it straightforward to model thin, thick and feedback events, including the opposite direction of the feedback.
* **Pub/Sub ready** - Native support for broker-based transports enables a future migration to a full publish/subscribe model by changing the server, not the messages.
* **Code generation** - Tools like the AsyncAPI generator can produce documentation, handlers and client libraries for many languages and protocols.
* **Validation & tooling** - AsyncAPI includes a validator and the payload is described with JSON Schema.
* **Fits the Edukoppeling contract register** for the business data part of a contract.

**Disadvantages:**

* **Double specification** - The existing OEAPI REST contract remains in OpenAPI; adopting AsyncAPI adds a second specification to maintain, potentially causing divergence if changes are not kept in sync. This is limited when the AsyncAPI document references the schemas from the OpenAPI document, as in the example.
* **Tooling maturity** - While AsyncAPI tooling is improving, it is still less mature and less widely adopted in the Go ecosystem compared to OpenAPI generators. AsyncAPI 3.x support differs per tool.
* **Learning curve** - Teams need to become familiar with a new spec format and its tooling, which may increase onboarding time.

## Decision

The Technical Working Group chose **Option 1: OpenAPI with webhooks** for now.

AsyncAPI is not adopted at this moment. The main reasons are that only HTTP bindings are in scope, that the OpenAPI webhooks describe the responses, retries and security of an HTTP delivery, and that they live in the same document and toolchain as the REST endpoints. AsyncAPI can be reconsidered as a separate decision when a use case for brokers (publish/subscribe) arises. The CloudEvents messages and their schemas do not change in that case.

## Consequences

* The OpenAPI specification gets a top-level `webhooks` section with two webhooks: `eventNotification` (thin and thick events, based on one schema) and `eventFeedback` (feedback from the receiver to the source). The files to add to the specification repository are in the specification change that belongs to this ADR.
* Event types, feedback types and the `source` URN structure are defined as schemas and enumerations in the specification. The `urn:oeapi:` namespace is provisional until it is registered.
* Subscriptions (endpoints, event types, credentials, consumers and versions) are agreed out of band and are not part of the specification. They are described in the documentation, see [delivery and registration](0007-attachments/delivery-and-registration.md).
* The specification defines no global security. The webhooks therefore state in their description that the sender authenticates itself at the receiver, with OAuth 2.0 client credentials over TLS expected, instead of defining a security scheme.
* Existing CI checks that lint the OpenAPI document (Spectral and vacuum) also check the webhook definitions. Whether the Zudoku renderer shows `webhooks` properly has to be verified.
* Webhooks give no subscription management, filtering or durable delivery. Retries, deduplication on `source` identity and `id`, and unavailability of receivers are handled by the implementations, as described in the attachments.
* A move to brokers later is a separate decision and an additional specification (for example AsyncAPI). The example `oeapi-6.0-asyncapi.yaml` next to this ADR is kept as a non-normative illustration. It is not part of the specification and is not maintained.
