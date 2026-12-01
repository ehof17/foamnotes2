# Validating tuning hypothesis in polars
1. Plan inspection
    - review [[Scan Scope]], projection flow, and filter placement
2. Targeted experiments
    - Change 1 thing under controlled conditions so the result stays clear and do not confuse one change with another
3. Measured Comparison
    - Repeatable before and after results to see if the tuning idea improves workload

```python
# ------------------------------------------------------------
# STEP 1
# Baseline query
# Hypothesis:
# This workload may be slow because it scans too many files
# and carries unnecessary text data.
# ------------------------------------------------------------

baseline_lf = (
    pl.scan_parquet(FULL_PATH)
    .select([
        "order_date",
        "region",
        "product_category",
        "notes",
        "quantity",
        "unit_price",
        "discount_pct"
    ])
    .with_columns([
        pl.col("notes").str.to_lowercase().alias("notes_lower"),
        (pl.col("quantity") * pl.col("unit_price") * (1 - pl.col("discount_pct"))).alias("sales")
    ])
    .filter(
        (pl.col("region") == "West") &
        (pl.col("order_date").dt.month().is_in([10, 11, 12]))
    )
    .group_by("product_category")
    .agg(pl.col("sales").sum().alias("total_sales"))
    .sort("total_sales", descending=True)
)

print("BASELINE PLAN")
print(baseline_lf.explain())

start = time.perf_counter()
baseline_result = baseline_lf.collect()
baseline_elapsed = time.perf_counter() - start

print("\nBASELINE RESULT")
print(baseline_result)
# SORT BY [descending: [true]] [col("total_sales")]
#   AGGREGATE[maintain_order: false]
#     [col("sales").sum().alias("total_sales")] BY [col("product_category")]
#     FROM
#      WITH_COLUMNS:
#      [[([(col("quantity").cast(Float64)) * (col("unit_price"))]) * ([(1.0) - (col("discount_pct"))])].alias("sales")] 
#       simple π 4/4 ["product_category", "quantity", ... 2 other columns]
#         Parquet SCAN [data/polars_module1_demo/orders_by_month/year=2024/month=01/orders.parquet, ... 11 other sources]
#         PROJECT 6/18 COLUMNS
#         SELECTION: [(col("order_date").dt.month().cast(Int64).is_in([[10, 11, 12]])) & ([(col("region")) == ("West")])]
#         ESTIMATED ROWS: 510468
print(f"\nBASELINE ELAPSED: {baseline_elapsed:.4f} seconds")
#  0.0165 seconds
```
### Experiment 1.
- Change 1 thing, stop, and measure
```python
# ------------------------------------------------------------
# STEP 2
# Experiment 1
# Validate hypothesis: broad scan scope is part of the problem
# Change only one thing:
# restrict the scan to Q4 files
# ------------------------------------------------------------

experiment_1_lf = (
    pl.scan_parquet(Q4_PATH)
    .select([
        "region",
        "product_category",
        "notes",
        "quantity",
        "unit_price",
        "discount_pct"
    ])
    .with_columns([
        pl.col("notes").str.to_lowercase().alias("notes_lower"),
        (pl.col("quantity") * pl.col("unit_price") * (1 - pl.col("discount_pct"))).alias("sales")
    ])
    .filter(pl.col("region") == "West")
    .group_by("product_category")
    .agg(pl.col("sales").sum().alias("total_sales"))
    .sort("total_sales", descending=True)
)

print("\nEXPERIMENT 1 PLAN")
print(experiment_1_lf.explain())
# SORT BY [descending: [true]] [col("total_sales")]
#   AGGREGATE[maintain_order: false]
#     [col("sales").sum().alias("total_sales")] BY [col("product_category")]
#     FROM
#      WITH_COLUMNS:
#      [[([(col("quantity").cast(Float64)) * (col("unit_price"))]) * ([(1.0) - (col("discount_pct"))])].alias("sales")] 
#       simple π 4/4 ["product_category", "quantity", ... 2 other columns]
#         Parquet SCAN [data/polars_module1_demo/orders_by_month/year=2024/month=10/orders.parquet, ... 2 other sources]
#         PROJECT 5/18 COLUMNS
#         SELECTION: [(col("region")) == ("West")]
#         ESTIMATED ROWS: 127746

start = time.perf_counter()
experiment_1_result = experiment_1_lf.collect()
experiment_1_elapsed = time.perf_counter() - start

print("\nEXPERIMENT 1 RESULT")
print(experiment_1_result)
print(f"\nEXPERIMENT 1 ELAPSED: {experiment_1_elapsed:.4f} seconds")
# EXPERIMENT 1 ELAPSED: 0.0078 seconds
```
### Experiment 2.
- unused lowercase transformation

```python
# ------------------------------------------------------------
# STEP 3
# Experiment 2
# Validate hypothesis: unnecessary text work is also part of
# the problem
# Change only one additional thing:
# remove the unused notes transformation
# ------------------------------------------------------------

experiment_2_lf = (
    pl.scan_parquet(Q4_PATH)
    .select([
        "region",
        "product_category",
        "quantity",
        "unit_price",
        "discount_pct"
    ])
    .filter(pl.col("region") == "West")
    .with_columns(
        (pl.col("quantity") * pl.col("unit_price") * (1 - pl.col("discount_pct"))).alias("sales")
    )
    .group_by("product_category")
    .agg(pl.col("sales").sum().alias("total_sales"))
    .sort("total_sales", descending=True)
)

print("\nEXPERIMENT 2 PLAN")
print(experiment_2_lf.explain())

# SORT BY [descending: [true]] [col("total_sales")]
#   AGGREGATE[maintain_order: false]
#     [col("sales").sum().alias("total_sales")] BY [col("product_category")]
#     FROM
#      WITH_COLUMNS:
#      [[([(col("quantity").cast(Float64)) * (col("unit_price"))]) * ([(1.0) - (col("discount_pct"))])].alias("sales")] 
#       simple π 4/4 ["product_category", "quantity", ... 2 other columns]
#         Parquet SCAN [data/polars_module1_demo/orders_by_month/year=2024/month=10/orders.parquet, ... 2 other sources]
#         PROJECT 5/18 COLUMNS
#         SELECTION: [(col("region")) == ("West")]
#         ESTIMATED ROWS: 127746


start = time.perf_counter()
experiment_2_result = experiment_2_lf.collect()
experiment_2_elapsed = time.perf_counter() - start

print("\nEXPERIMENT 2 RESULT")
print(experiment_2_result)
print(f"\nEXPERIMENT 2 ELAPSED: {experiment_2_elapsed:.4f} seconds")
# EXPERIMENT 2 ELAPSED: 0.0074 seconds

```

[Scan Scope]: <Scan Scope.md> "Scan Scope"
