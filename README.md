# ViewPack: Robust Execution of Package Queries with Imperative UDF Constraints

Haoran Luo, Chen Jason Zhang, Yuanfeng Song, Qi Shao, and Raymond Chi-Wing Wong

ViewPack is an execution engine for ordered package queries. It searches a catalog for a sequence of tuples, builds a view of that sequence, and checks the view against constraints written as Python user-defined functions (UDFs).

> [!NOTE]
> This repository currently contains the project overview. We plan to publish the ViewPack source code, benchmarks, and experiment logs here when we submit the full paper.

## An itinerary example

Suppose a traveler needs to reach a museum by 17:00. Two possible replacements for an earlier stop would get the traveler there at 17:05 and 18:30. A Python UDF returns `False` for both itineraries. ViewPack can rank the first edit higher because it misses the deadline by only five minutes instead of ninety. The original Python condition still determines whether an itinerary passes.

## How ViewPack works

1. **Find candidate tuples.** ViewPack uses program slicing and symbolic execution to trace how the UDF uses constants in comparisons. It then probes hash and sorted indexes for relevant catalog tuples.
2. **Rank candidate edits.** An instrumented copy of the UDF computes branch distances that measure how close a candidate comes to satisfying a comparison, even when the function uses flags or early returns.
3. **Update the materialized view.** Changing one stop can shift every later arrival that day. ViewPack tracks the state passed between partitions and updates the affected parts of the view, integrity checks, and UDF results. These incremental checks preserve the verdicts of full evaluation in Python.

## Evaluation

We evaluate ViewPack on travel planning (ChinaTravel), vehicle routing, and job scheduling. The experiments measure how often the engine finds a feasible sequence under equivalent UDF rewrites, how latency changes as the catalog grows, and whether incremental checks agree with full evaluation in Python.
