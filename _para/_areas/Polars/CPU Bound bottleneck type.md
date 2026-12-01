
# CPU Bound bottleneck type

```python
# ------------------------------------------------------------
# BAD VERSION
# Same final result, but forces extra CPU-heavy work
# through unnecessary string processing and conditional logic
# ------------------------------------------------------------
DATA_PATH = "data/polars_module1_demo/orders_by_month/year=2024/month=1[0-2]/orders.parquet"
bad_lf = (
    pl.scan_parquet(DATA_PATH)
    .select([
        "product_category",
        "region",
        "channel",
        "status",
        "notes",
        "quantity",
        "unit_price",
        "discount_pct"
    ])
    .filter(pl.col("region") == "West")
    .with_columns([
        pl.col("notes").str.to_lowercase().alias("notes_lower"),
        pl.col("notes").str.replace_all("customer", "client").alias("notes_rewritten"),
        pl.col("notes").str.len_chars().alias("note_length"),
        (pl.col("quantity") * pl.col("unit_price") * (1 - pl.col("discount_pct"))).alias("base_sales")
    ])
    .with_columns([
        pl.when(pl.col("notes_lower").str.contains("priority")).then(pl.lit(1.0))
          .when(pl.col("notes_lower").str.contains("return")).then(pl.lit(1.0))
          .otherwise(pl.lit(1.0))
          .alias("note_factor"),
# Extra string processing..
        pl.when(pl.col("channel") == "Online").then(pl.lit(1.0))
          .when(pl.col("channel") == "Retail").then(pl.lit(1.0))
          .otherwise(pl.lit(1.0))
          .alias("channel_factor"),

        pl.when(pl.col("status") == "Completed").then(pl.lit(1.0))
          .when(pl.col("status") == "Returned").then(pl.lit(1.0))
          .when(pl.col("status") == "Pending").then(pl.lit(1.0))
          .otherwise(pl.lit(1.0))
          .alias("status_factor"),

        pl.when(pl.col("note_length") > 20).then(pl.lit(1.0))
          .otherwise(pl.lit(1.0))
          .alias("length_factor")
    ])
    .with_columns([
        (
            pl.col("base_sales")
            * pl.col("note_factor")
            * pl.col("channel_factor")
            * pl.col("status_factor")
            * pl.col("length_factor")
        ).alias("sales")
    ])
    .group_by("product_category")
    .agg(pl.col("sales").sum().alias("total_sales"))
    .sort("total_sales", descending=True)
)

print("BAD PLAN")
print(bad_lf.explain())
# SORT BY [descending: [true]] [col("total_sales")]
#   AGGREGATE[maintain_order: false]
#     [col("sales").sum().alias("total_sales")] BY [col("product_category")]
#     FROM
#      WITH_COLUMNS:
#      [[([([([(col("base_sales")) * (col("note_factor"))]) * (col("channel_factor"))]) * (col("status_factor"))]) * (col("length_factor"))].alias("sales")] 
#       simple π 14/14 ["product_category", "channel", ... 12 other columns]
#          WITH_COLUMNS:
#          [when(col("notes_lower").str.contains(["priority"])).then(dyn float: 1).otherwise(when(col("notes_lower").str.contains(["return"])).then(dyn float: 1).otherwise(dyn float: 1)).alias("note_factor"), when([(col("note_length")) > (20)]).then(dyn float: 1).otherwise(dyn float: 1).alias("length_factor")] 
#            WITH_COLUMNS:
#            [col("notes").str.to_lowercase().alias("notes_lower"), col("notes").str.len_chars().alias("note_length"), [([(col("quantity").cast(Float64)) * (col("unit_price"))]) * ([(1.0) - (col("discount_pct"))])].alias("base_sales"), when([(col("channel")) == ("Online")]).then(dyn float: 1).otherwise(when([(col("channel")) == ("Retail")]).then(dyn float: 1).otherwise(dyn float: 1)).alias("channel_factor"), when([(col("status")) == ("Completed")]).then(dyn float: 1).otherwise(when([(col("status")) == ("Returned")]).then(dyn float: 1).otherwise(when([(col("status")) == ("Pending")]).then(dyn float: 1).otherwise(dyn float: 1))).alias("status_factor")] 
#             simple π 7/7 ["product_category", "channel", ... 5 other columns]
#               Parquet SCAN [data/polars_module1_demo/orders_by_month/year=2024/month=10/orders.parquet, ... 2 other sources]
#               PROJECT 8/18 COLUMNS
#               SELECTION: [(col("region")) == ("West")]
#               ESTIMATED ROWS: 127746
start = time.perf_counter()
bad_result = bad_lf.collect()
bad_elapsed = time.perf_counter() - start

print("\nBAD RESULT")
print(bad_result)
print(f"\nBAD ELAPSED: {bad_elapsed:.4f} seconds")

```


```python
# ------------------------------------------------------------
# GOOD VERSION
# Same final result
# Removes unnecessary CPU-heavy work
# ------------------------------------------------------------

good_lf = (
    pl.scan_parquet(DATA_PATH)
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
start = time.perf_counter()
good_result = good_lf.collect()
good_elapsed = time.perf_counter() - start

print("\nGOOD RESULT")
print(good_result)
print(f"\nGOOD ELAPSED: {good_elapsed:.4f} seconds")


```
