> These timings describe a prior release. For the current workload see the [benchmark procedure](reference/REBUILD.md).

# Late Edo Japanese Temporal Clock on Linux x86-64

The released C 1.0.13 module occupied 26,760 bytes. The stripped C++20 1.0.14 portable module occupies 21,696 bytes, a reduction of 18.9%. The trained native module occupies 21,696 bytes on this host. Both builds have zero dynamic imports and zero required libraries.

## Portable benchmark

| Operation | Original ns | C++20 ns | Old / new |
| --- | ---: | ---: | ---: |
| Format, default | 8072.02 | 1559.84 | 5.17× |
| Format, fine request | 10158.25 | 1325.06 | 7.67× |
| Next tick, default | 125009.22 | 43512.33 | 2.87× |
| Next tick, fine request | 120325.36 | 41337.98 | 2.91× |

Each value is the median thread CPU time per call over 15 alternating batches of 1,600 calls. Both modules used the same Common loader, instants and coordinates. Formatting used Australian English and alternated horizontal and vertical layouts. The fine request sets the host precision flag. A clock with fixed units can return the same result for both requests. Ratios greater than one favour the rewrite. Batch times varied on this shared build host. Small differences can be noise. [The raw data](../VALIDATION-RESULTS.json) includes the measured ranges.

## Reproduction

Extract the original module from the [1.0.13 release](https://github.com/Infiltrator-Projects/Clock-Japanese-Temporal/releases/tag/v1.0.13) and check its digest against the [review](FORENSIC-AUDIT.md). Run `make -s benchmark BASELINE="/absolute/path/to/Late Edo Japanese Temporal Clock.so"` in this checkout. The [correctness tests](VALIDATION.md) run separately from the benchmark.
