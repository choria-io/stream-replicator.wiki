Advisories are created for sampled streams as described in [Sampling-Messages](Sampling-Messages). Read on for full detail about those advisories.

Advisories are published to the NATS Server hosting the Source Stream. These advisories could be stored in a Stream and that Stream can also be replicated elsewhere - allowing a large shared real time view of an entire multi location fleet to be build.

When Advisories are published to a Stream one can configure them to be Reliable meaning each message will be tried 10 times on a Backoff policy.  Still does not ensure they are 100% reliable but does make them weather short outages.

Advisories should therefor not be the only way you use to calculate expiring nodes but to augment another system giving it an insight it could not otherwise have if it was build using Sampled data.

## Advisory Schema

Every advisory message has a `protocol` key with the value `io.choria.sr.v2.age_advisory`. This indicates the schema for this message is [https://choria.io/schemas/sr/v2/age_advisory.json](https://choria.io/schemas/sr/v2/age_advisory.json).

## Advisory Details

Each advisory looks like this:

```json
{
  "protocol": "io.choria.sr.v2.age_advisory",
  "event_id": "26QSY17sb9aJL6UPPG6MLOVjIrE",
  "inspect_field": "sender",
  "age": 3600,
  "seen": 1647351430,
  "replicator": "US-EAST",
  "timestamp": 1647355030,
  "event": "timeout",
  "value": "some.host.example.net"
}
```

|Field|Description|
|-----|-----------|
|`protocol`|Constant indicating the schema|
|`event_id`|A unique correlation ID per event, k-sortable|
|`inspect_field`|The key being inspected in the data that caused the advisory|
|`age`|The time since this sender last checked in, seconds|
|`seen`|Unix time in UTC this sender was last seen|
|`replicator`|A unique indicator of the stream replicator where this advisory originated from. `name` in the main config section|
|`timestamp`|The time this advisory was generated.  Unix timestamp in UTC|
|`event`|The type of advisory. `new`, `timeout`, `recover` or `expire`|
|`value`|The value found in the sent data that identifies the unique sender|