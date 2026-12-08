[[Data Ingestion Design Patterns]]
# Passthrough Replicator Pattern
- If you have a dev, staging, prod that use a reference dataset with device parameters that you load daily on production from an external api.
- You want to put the dataset on dev and stagign.
- The loading process is not idempotent, so you can't have dev/stg re run what live did. It may return different results

- Can be set up at the compute level or infrastructure level

### Compute level passthrough Replicator
- Relies on EL job. No transformation, just copying the data overcome

### Infrastructure level passthrough Replicator
- Replication policy document where you configure the input and output location and let the data storage provider replicate the records on your behalf

[Data Ingestion Design Patterns]: <Data Ingestion Design Patterns.md> "Data Ingestion Design Patterns"
