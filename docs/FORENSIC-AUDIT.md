> Historical record from an earlier revision. Its test paths, dependencies and results belong to that revision. See the [current reference and test scope](reference/COVERAGE.md).

# Review of 1.0.13

A rejected output leaves the buffer and length untouched. The timer wakes on the first valid millisecond after polar unavailability. The late Edo depression angle is 7 degrees 21 minutes 40 seconds.

The [baseline](https://github.com/Infiltrator-Projects/Clock-Japanese-Temporal/tree/28f4588ee60c7935a352d0f221fceb4c3e295e16) module has SHA-256 `a64650a4c8060a4b280cb773d88c1e1eb1043b63c6c491bdc4923dd6d59a6c2e`. Its portable Debian archive has SHA-256 `c715bd17544ddcfc03ae981d1a2c47796ef54f5179f34072a563e70944c78b86`.

The [regression suite](../tests/clock-contract.cpp) exercises the provider and the public loader. The reference implementation is separate from the production headers. These tests establish agreement with the stated clock model. They do not measure the accuracy of real-world observations.
