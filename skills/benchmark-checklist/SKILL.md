---
name: benchmark-checklist
description: "Vet a performance measurement before reporting or acting on it. Use when running a benchmark or reporting a measured speedup or regression."
---

# Benchmark checklist

First write the claim you expect to ship ("export is 30% faster at p50 on 60k rows"), read the measurement script, and check the machine's load. If it is busy, alternate the sides and say so.

Answer each question with evidence from a run. For a quick ballpark the user asked for, one run is enough: check 4 and 7 and say it is one run. A choice between options is never a ballpark.

1. **Why not double?** Name the limiter. Profile in a run you do not report. Check the load generator is not the limit.
2. **Was it tuned?** Run every side as production does: release build, settings, caches, data. Never pick a winner over an untuned side.
3. **Did it break limits?** Check the number against bandwidth, cores and the share of the run that changed.
4. **Did it error?** Count failures and check outputs are correct.
5. **Does it reproduce?** At least 5 runs per side, alternating. A gap inside the variation is no difference.
6. **Does it matter?** Measure the end-to-end path the user waits on and give the micro result as a share of it.
7. **Did it even happen?** Confirm the work ran inside the timed region. Lazy code and timeouts fake results.

## Report

- Lead with the verdict: faster, slower, no measurable difference or inconclusive.
- Give the number with unit, run count, range and limiter: "p50 41 ms -> 33 ms, median of 7 runs per side, range 32 to 35 ms after, bound by JSON parsing on one core."
- It is inconclusive if you claim a difference without a limiter, a side ran untuned, or 4 or 7 went unchecked. Name the gap.
- A pull request body gets one primary number; runs and evidence go in a linked note.

*Adapted from [cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack) (MIT; see [LICENSE-pstack.txt](LICENSE-pstack.txt)).*
