[[Data Ingestion Design Patterns]]
# Incremental Loader
- 2 possible implementations, depending on the input data structure
1. Delta column to identify rows added since last run. Typically for event driven data this column will be ingestion time
2. Time partitioned datasets. Ingestion job uses time based partitions to detect the whole new bunch of records to ingest. To ensure a new partition can be ingested, you can use the [[Readiness Marker Pattern]]

If the ingestion process relies on the delta column, it cannot work out of the box for deleted rows.
If a provider deletes a row, the input will remove it. But it still present on your version of the dataset.
To overcome this, use soft deletes, where the producer does not delete the data but instead marks it as removed

WIll not work for all use cases. When tyou need a lower ingest latency or built in support for physical deletes, [[Change Data Capture Pattern]] is a better choice

[Data Ingestion Design Patterns]: <Data Ingestion Design Patterns.md> "Data Ingestion Design Patterns"
[Readiness Marker Pattern]: <Readiness Marker Pattern.md> "Readiness Marker Pattern"
