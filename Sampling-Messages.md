## Overview

It's often a case that data in a specific location is produced frequently for maximal correctness of local data sources but in an archive or system that calls into those locations data freshness is not the most important property.

Stream Replicator supports sampling data from the Source and only sending a subset of data to the Target which can greatly improve the efficiency wrt network use and resources in the central archive.

Given data like this sent from every node in the fleet at a 5 minute interval:

```json
{
  "sender":"some.host.example.net",
  "metadata": {}
}
```

We want to copy the message to target only when:

 * `some.host.example.net` was seen for the first time
 * If the payload changes significantly in size
 * Once per hour

We optionally want to raise advisories when:

 * A `new` advisory the first time `some.host.example.net` was seen
 * Should `some.host.example.net` not be seen for 12 minutes send a `timeout` warning advisory
 * Should `some.host.example.net` not be seen for over an hour send an `expire` advisory and treat it again as new should it return
 * Should `some.host.example.net` return between `expire` and `timeout` send a `recovery` advisory and resume normal hourly samples

Together this allows the central archive to have fresh data for any new node or node that started gathering metadata after being new and a near real time view of availability of any specific node with enough information to maintain it's local cache of data.

