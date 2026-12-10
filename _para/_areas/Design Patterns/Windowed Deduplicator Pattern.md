[[Error Management Design Patterns]]
# Windowed Deduplicator
Identify deduplication attributes that guarantee uniqueness of each record.
Identify deduplications scope
    - For batch jobs, this is probably the currently processed dataset
    - For streaming, its time based windows

For streaming jobs, we need to have a state store.
A dedupe task checks the state store for if the record was already processed. If so it skips. If not, it will send it to the data processing task.
After the data processing task completes, it will need to update the state store.

There are 3 types of state stores: Local, local w/failover, remote. Decrease in latency, increase in resiliency tradeoff

[Error Management Design Patterns]: <Error Management Design Patterns.md> "Error Management Design Patterns"
