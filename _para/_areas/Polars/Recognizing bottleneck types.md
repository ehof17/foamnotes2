
[[IO bound bottleneck type]]
- Broad scans
- High data movement

[[CPU Bound bottleneck type]]
- Expensive transforms
- Sorts
- Aggregations

[[Memory Bound bottleneck type]]
- Large intermediate results and avoidable Materialization

Do not optimize by instinct. Instead, identify which type of bottleneck is in front of us and tune appropriately.

[IO bound bottleneck type]: <IO bound bottleneck type.md> "IO bound bottleneck type"
[CPU Bound bottleneck type]: <CPU Bound bottleneck type.md> "CPU Bound bottleneck type"
[Memory Bound bottleneck type]: <Memory Bound bottleneck type.md> "Memory Bound bottleneck type"
