# Planning Benchmark Evaluator

Public evaluator bundle for the Planning Benchmark.

This repo intentionally contains evaluator-only assets that should not live inside the benchmark planner repo:

- `requirements_catalog_v1.md`
- `requirements_catalog_v1.json`

The benchmark repo downloads these files into a local `evaluator/` folder before Step 2.

Versioning rule:
- do not silently replace a published catalog with a meaningfully different denominator
- publish a new versioned catalog file instead
