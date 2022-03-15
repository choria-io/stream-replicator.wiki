The most common configuration is simply to copy all messages from a Source to a Target.

We won't show the overall replication configuration, see [General Configuration and Deployment](General-Configuration-and-Deployment) for an intro.

## Configuring the Stream

One can configure multiple streams and a Replicator will be configured for each Stream.  Today the only mode we support is single worker, order preserving, copy from one Stream to another.

## Sources and Targets

A Source is where the messages are and a Target is where they are being copied. 

### Copying Entire Streams

The settings below will copy `NODE_DATA` from `nats.us-east.example.net` to `nats.central.example.net`, both streams must exist and it must be called `NODE_DATA` on both sides.

```yaml
streams:
  - stream: NODE_DATA
    source_url: nats://nats.us-east.example.net:4222
    target_url: nats://nats.central.example.net:4222
```

### Copying to differently named Streams

The target stream name can be set to a different name than the source.  

```yaml
streams:
  - stream: NODE_DATA
    target_stream: FLEET_NODES
    target_subject_prefix: FLEET_NODES
    source_url: nats://nats.us-east.example.net:4222
    target_url: nats://nats.central.example.net:4222
```

We also show the optional `target_subject_prefix` setting. This will prepend the prefix to the subjects in the source stream.  So if the source was `NODE_DATA.host.example.net` then the subjects in the target would be `FLEET_NODES.NODE_DATA.host.example.net`.

### Setting initial starting location

One might want to avoid copying the entire stream from Source to Target, especially when first setting up replication between existing locations.

We support the following settings to influence starting point:

|Setting|Description|Example|
|-------|-----------|-------|
|`start_sequence`|A specific message sequence to start at in the Source stream|`1024`|
|`start_time`|A specific start time to start at in the Source stream, has to be RFC3339 format|`2006-01-02T15:04:05Z07:00`|
|`start_delta`|Calculates a relative start time using this delta, supports `h`, `d`, `w`, `M` and `Y` units|`1w`|
|`start_at_end`|Sends the next message that arrives as the first one|`true`|
