# Packaging Polars processing code into deployable, configurable jobs
- Clear shape
- Easy to run again
- Adjust safely
- Able to hand to someone else


### Structuring polars code into reusable modules
1. transformation logic
    - Keeps data shaping separate from execution flow
2. Configuration handling
    - Isolate runtime inputs from processing logic
3. Clean entrypoint
    - Makes the job easy to run, test, and deploy


main.py
- creates config object, and runs job with the config
app/config.py
- bundles config as dataclass, describing run
app/transforms.py
- Business logic/polars lazy frame creation
app/runner.py
- runner executes the plan
