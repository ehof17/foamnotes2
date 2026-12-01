
# Memory Bound bottleneck type
- Intermediate shape matters. Keeping too much data around for too long can push memeory pressur higher quickly
- 

``` python
DATA_PATH = "data/polars_module1_demo/orders_by_month/*/*/*.parquet"
# ------------------------------------------------------------
# BAD VERSION
# Reads the full yearly path
# Carries wide text data
# Materializes a large intermediate result before reduction
# Sorts the larger intermediate data
# ------------------------------------------------------------

bad_start = time.perf_counter()

bad_intermediate = (
    pl.scan_parquet(DATA_PATH)
    .select([
        "order_id",
        "order_date",
        "customer_id",
        "product_id",
        "product_category",
        "region",
        "channel",
        "status",
        "notes",
        "quantity",
        "unit_price",
        "discount_pct",
        "shipping_cost"
    ])
    .with_columns([
        (pl.col("quantity") * pl.col("unit_price") * (1 - pl.col("discount_pct"))).alias("sales"),
        (pl.col("quantity") * pl.col("shipping_cost")).alias("shipping_total"),
        pl.col("notes").str.to_lowercase().alias("notes_lower"),
        pl.col("notes").str.len_chars().alias("note_length")
    ])
    .filter( # Data keeps getting wider until the end here filters it
        (pl.col("region") == "West") &
        (pl.col("order_date").dt.month().is_in([10, 11, 12])) 
    )
    .sort(["customer_id", "product_id", "order_date"])
    .collect()
)

print("BAD INTERMEDIATE SHAPE")
print(bad_intermediate.shape)
# (52715, 17)
bad_result = (
    bad_intermediate
    .group_by("product_category")
    .agg(pl.col("sales").sum().alias("total_sales"))
    .sort("total_sales", descending=True)
)

bad_elapsed = time.perf_counter() - bad_start

print("\nBAD RESULT")
print(bad_result)
print(f"\nBAD ELAPSED: {bad_elapsed:.4f} seconds")
```
```python
# ------------------------------------------------------------
# GOOD VERSION
# Restricts scan to Q4 files
# Selects only needed columns
# Avoids materializing a large intermediate result
# Reduces the data directly in the lazy pipeline
# ------------------------------------------------------------

good_lf = (
    pl.scan_parquet("data/polars_module1_demo/orders_by_month/year=2024/month=1[0-2]/orders.parquet")
    .select([
        "product_category",
        "region",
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

print("\nGOOD PLAN")
print(good_lf.explain())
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


good_start = time.perf_counter()
good_result = good_lf.collect()
good_elapsed = time.perf_counter() - good_start

print("\nGOOD RESULT")
print(good_result)
print(f"\nGOOD ELAPSED: {good_elapsed:.4f} seconds")

```
