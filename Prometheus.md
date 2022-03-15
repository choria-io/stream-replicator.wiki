We have extensive Prometheus Metrics about the operation of the system allowing you to track message counts, size and efficiency of the Sampling feature.

Check back again later for details, for now here's Prometheus data from a running instance that's encountered no errors:

```
# HELP choria_stream_replicator_advisor_total_messages The total number of advisories sent
# TYPE choria_stream_replicator_advisor_total_messages counter
choria_stream_replicator_advisor_total_messages{advisory="expire",replicator="US-EAST",stream="CHORIA_REGISTRATION"} 5979
choria_stream_replicator_advisor_total_messages{advisory="new",replicator="US-EAST",stream="CHORIA_REGISTRATION"} 6394
choria_stream_replicator_advisor_total_messages{advisory="recover",replicator="US-EAST",stream="CHORIA_REGISTRATION"} 587
choria_stream_replicator_advisor_total_messages{advisory="timeout",replicator="US-EAST",stream="CHORIA_REGISTRATION"} 6508
# HELP choria_stream_replicator_replicator_processing_time_seconds How long it took to process messages
# TYPE choria_stream_replicator_replicator_processing_time_seconds summary
choria_stream_replicator_replicator_processing_time_seconds_sum{replicator="US-EAST",stream="CHORIA_REGISTRATION"} 234.20197870601044
choria_stream_replicator_replicator_processing_time_seconds_count{replicator="US-EAST",stream="CHORIA_REGISTRATION"} 1.490895e+06
# HELP choria_stream_replicator_replicator_skipped_messages How many messages were skipped due to limiter configuration
# TYPE choria_stream_replicator_replicator_skipped_messages counter
choria_stream_replicator_replicator_skipped_messages{replicator="US-EAST",stream="CHORIA_REGISTRATION"} 1.483676e+06
# HELP choria_stream_replicator_replicator_stream_lag_messages How many messages from the end of the stream the current processing point is
# TYPE choria_stream_replicator_replicator_stream_lag_messages gauge
choria_stream_replicator_replicator_stream_lag_messages{replicator="US-EAST",stream="CHORIA_REGISTRATION"} 0
# HELP choria_stream_replicator_replicator_total_bytes The size of messages processed including ones that would be ignored
# TYPE choria_stream_replicator_replicator_total_bytes counter
choria_stream_replicator_replicator_total_bytes{replicator="US-EAST",stream="CHORIA_REGISTRATION"} 2.7676963171e+10
# HELP choria_stream_replicator_replicator_total_messages The total number of messages processed including ones that would be ignored
# TYPE choria_stream_replicator_replicator_total_messages counter
choria_stream_replicator_replicator_total_messages{replicator="US-EAST",stream="CHORIA_REGISTRATION"} 1.490895e+06
# HELP choria_stream_replicator_tracker_total_items Number of entries being tracked
# TYPE choria_stream_replicator_tracker_total_items gauge
choria_stream_replicator_tracker_total_items{replicator="US-EAST",stream="CHORIA_REGISTRATION"} 5558
```