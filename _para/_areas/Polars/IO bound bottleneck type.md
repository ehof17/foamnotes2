
# IO bound bottleneck type

```python
# ------------------------------------------------------------
# BAD VERSION
# Reads all months
# Forces the notes column into execution
# Filters to Q4 only after scanning the full yearly path
# ------------------------------------------------------------
DATA_PATH = "data/polars_module1_demo/orders_by_month/*/*/*.parquet"
bad_lf = (
    pl.scan_parquet(DATA_PATH)
    .with_columns([
        pl.col("notes").str.len_chars().alias("note_length"),
        (pl.col("quantity") * pl.col("unit_price") * (1 - pl.col("discount_pct"))).alias("sales")
    ])
    .filter(
        (pl.col("region") == "West") &
        (pl.col("product_category").is_in(["Electronics", "Office Supplies"])) &
        (pl.col("order_month").is_in([10, 11, 12]))
    )
    .group_by("product_category")
    .agg([
        pl.col("sales").sum().alias("total_sales"),
        pl.col("note_length").mean().alias("avg_note_length")
    ])
    .sort("total_sales", descending=True)
)

print("BAD PLAN")
print(bad_lf.explain())
# SORT BY [descending: [true]] [col("total_sales")]
#   AGGREGATE[maintain_order: false]
#     [col("sales").sum().alias("total_sales"), col("note_length").mean().alias("avg_note_length")] BY [col("product_category")]
#     FROM
#      WITH_COLUMNS:
#      [col("notes").str.len_chars().alias("note_length"), [([(col("quantity").cast(Float64)) * (col("unit_price"))]) * ([(1.0) - (col("discount_pct"))])].alias("sales")] 
#       simple π 5/5 ["product_category", "notes", ... 3 other columns]
#         Parquet SCAN [data/polars_module1_demo/orders_by_month/year=2024/month=01/orders.parquet, ... 11 other sources]
#         PROJECT 7/18 COLUMNS
#         SELECTION: [([([(col("region")) == ("West")]) & (col("order_month").cast(Int64).is_in([[10, 11, 12]]))]) & (col("product_category").is_in([["Electronics", "Office Supplies"]]))]
#         ESTIMATED ROWS: 510468
start = time.perf_counter()
bad_result = bad_lf.collect()
bad_elapsed = time.perf_counter() - start

print("\nBAD RESULT")
print(bad_result)
print(f"\nBAD ELAPSED: {bad_elapsed:.4f} seconds")

```
We dont need to read in the whole dataset... we can limit to q4 files from the get go..
```python
# ------------------------------------------------------------
# GOOD VERSION
# Restricts scan to only Q4 files
# Reads only columns needed for the actual business result
# Removes unnecessary text processing
# ------------------------------------------------------------

good_lf = (
    pl.scan_parquet("data/polars_module1_demo/orders_by_month/year=2024/month=1[0-2]/orders.parquet")
    .select([
        "region",
        "product_category",
        "quantity",
        "unit_price",
        "discount_pct"
    ])
    .filter(
        (pl.col("region") == "West") &
        (pl.col("product_category").is_in(["Electronics", "Office Supplies"]))
    )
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
#         SELECTION: [(col("product_category").is_in([["Electronics", "Office Supplies"]])) & ([(col("region")) == ("West")])]
#         ESTIMATED ROWS: 127746
start = time.perf_counter()
good_result = good_lf.collect()
good_elapsed = time.perf_counter() - start

print("\nGOOD RESULT")
print(good_result)
print(f"\nGOOD ELAPSED: {good_elapsed:.4f} seconds")

```
