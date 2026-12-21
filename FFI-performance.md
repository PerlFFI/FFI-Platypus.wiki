# FFI performance: Platypus 2.12, Platypus 2.16_01 and Affix

A comparison of FFI::Platypus 2.12 and 2.16_01 (both with `api => 2`), and Affix v1.4.4, on the 55 cases of [FFI-Performance](https://github.com/PerlFFI/FFI-Performance) (main at 9a51313), run in December 2026.

## Summary

- **2.16_01 is faster than 2.12 in every case**, attached and through `call`:

  | | PlatypusAttach | PlatypusCall |
  |---|---:|---:|
  | cases 01–36 (scalars, pointers, records, callbacks, handles) | −29.5% | −15.8% |
  | cases 37–55 (array arguments) | −36.5% | −28.0% |

  These are geometric means of the per-case change in CPU time per call.
- **The largest single gain is the Perl callback** (case 27): 555 → 189 ns attached, 628 → 277 ns through `call`.
- **Unsigned arrays are about twice as fast** (`uint32[]`, `uint8[]`: −47% to −51%), and `sint32[]`, `double[]` and written-back arrays are 30–40% faster attached.
- **Against Affix, on cases 01–36:** 2.12 attached was about 30% slower than Affix; 2.16_01 attached is about 10% faster. Affix still wins 17 of the 31 cases it supports: the simplest scalar calls (where it has specialized XSUBs), calls with many integer arguments, and records passed or returned by value. Platypus wins pointers, opaque handles, strings, variadic functions and the callback.
- **On arrays, 2.16_01 attached is faster than Affix in 18 of 19 cases**, about 2.5× on average. The exception is case 50, a `double[]` of integer (IV) elements (see Notes).

2.16_01 includes several releases of changes since 2.12, among them faster array argument marshalling ([#447](https://github.com/PerlFFI/FFI-Platypus/pull/447)) and libffi call plans ([#449](https://github.com/PerlFFI/FFI-Platypus/pull/449)). This comparison measures the releases as a whole and does not attribute gains to individual changes.

## Setup

- **Versions:** FFI::Platypus 2.12 from CPAN and 2.16_01 (tag `v2.16_01`). Both have the same libffi, 3.8.3 from Alien::FFI 0.27 (share install), statically linked, so only Platypus differs. Affix v1.4.4 is built by FFI-Performance's `./Build affix` (Affix and AffixNoFast, its build without specialized XSUBs).
- **Call plans:** `FFI_PLATYPUS_DEBUG_NO_CALL_PLAN` was unset, so 2.16_01 used call plans.
- **Machine:** AMD Ryzen AI 9 HX 370, Linux 7.0, perl 5.42.3 (x86_64-linux, 64-bit IVs), gcc 15.2.0 with `-O2`.
- **Method:** each implementation ran in its own perl process (FFI-Performance's worker processes), pinned to one CPU with `taskset -c 3`, at the default 10,485,760 iterations per case. Every case's result is checked for correctness before it is timed.
- **Order:** 2.16_01, 2.12, Affix, 2.12, 2.16_01, so each Platypus version has two rounds and slow drift in the machine favours neither. Affix ran one round.
- **Figures:** CPU time per call in ns, the faster of the two rounds for Platypus.

## Results

"change" is 2.16_01 against 2.12. "—" marks a case the implementation does not support (Affix has no equivalent of `object(Class)`).

### Cases 01–36

| case | attach 2.12 | attach 2.16_01 | change | call 2.12 | call 2.16_01 | change | Affix | AffixNoFast |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 01 single integer argument and return | 72.5 | 47.7 | -34.2% | 135.4 | 119.2 | -12.0% | 32.4 | 40.1 |
| 02 single string argument and return | 184.1 | 154.5 | -16.1% | 283.2 | 215.5 | -23.9% | 156.4 | 161.2 |
| 03 many integer arguments | 161.2 | 107.8 | -33.1% | 235.6 | 186.9 | -20.6% | 69.6 | 71.5 |
| 04 pointer to integer test | 113.5 | 69.6 | -38.7% | 178.3 | 142.1 | -20.3% | 172.6 | 178.3 |
| 05 of integer test | 164.0 | 112.5 | -31.4% | 236.5 | 197.4 | -16.5% | 189.8 | 196.5 |
| 06 writable pointer to integer test | 163.1 | 113.5 | -30.4% | 236.5 | 197.4 | -16.5% | 227.9 | 236.5 |
| 07 no arguments, integer return | 52.5 | 39.1 | -25.5% | 113.5 | 102.0 | -10.1% | 38.1 | 38.1 |
| 08 no arguments, void return | 37.2 | 26.7 | -28.2% | 89.6 | 80.1 | -10.6% | 27.7 | 26.7 |
| 09 signed 8-bit integer argument and return | 76.3 | 62.9 | -17.5% | 140.2 | 126.8 | -9.5% | 46.7 | 48.6 |
| 10 unsigned 8-bit integer argument and return | 78.2 | 59.1 | -24.4% | 139.2 | 124.9 | -10.3% | 42.9 | 40.1 |
| 11 signed 16-bit integer argument and return | 81.1 | 59.1 | -27.1% | 143.1 | 125.9 | -12.0% | 46.7 | 48.6 |
| 12 unsigned 16-bit integer argument and return | 77.2 | 57.2 | -25.9% | 145.9 | 124.0 | -15.0% | 41.0 | 41.0 |
| 13 signed 32-bit integer argument and return | 79.2 | 61.0 | -22.9% | 145.9 | 125.9 | -13.7% | 40.1 | 46.7 |
| 14 unsigned 32-bit integer argument and return | 78.2 | 57.2 | -26.8% | 144.0 | 127.8 | -11.3% | 32.4 | 42.0 |
| 15 signed 64-bit integer argument and return | 81.1 | 49.6 | -38.8% | 148.8 | 116.3 | -21.8% | 45.8 | 46.7 |
| 16 unsigned 64-bit integer argument and return | 69.6 | 41.0 | -41.1% | 132.6 | 110.6 | -16.5% | 42.9 | 40.1 |
| 17 float argument and return | 65.8 | 53.4 | -18.8% | 123.0 | 121.1 | -1.6% | 33.4 | 48.6 |
| 18 double argument and return | 67.7 | 53.4 | -21.1% | 130.7 | 121.1 | -7.3% | 32.4 | 40.1 |
| 19 two double arguments | 75.3 | 60.1 | -20.3% | 141.1 | 126.8 | -10.1% | 35.3 | 42.9 |
| 20 mixed scalar arguments | 157.4 | 113.5 | -27.9% | 224.1 | 186.0 | -17.0% | 75.3 | 74.4 |
| 21 six integer arguments | 120.2 | 81.1 | -32.5% | 182.2 | 150.7 | -17.3% | 56.3 | 53.4 |
| 22 opaque pointer argument and return | 73.4 | 48.6 | -33.8% | 137.3 | 107.8 | -21.5% | 163.1 | 176.4 |
| 23 record passed by pointer | 76.3 | 42.9 | -43.8% | 139.2 | 111.6 | -19.9% | 172.6 | 196.5 |
| 24 record passed by value | 110.6 | 92.5 | -16.4% | 165.0 | 150.7 | -8.7% | 63.9 | 65.8 |
| 25 record returned by value | 154.5 | 135.4 | -12.3% | 210.8 | 202.2 | -4.1% | 74.4 | 78.2 |
| 26 variadic function | 111.6 | 72.5 | -35.0% | 176.4 | 143.1 | -18.9% | 291.8 | 280.4 |
| 27 native function calling a Perl callback | 555.0 | 188.8 | -66.0% | 627.5 | 276.6 | -55.9% | 203.1 | 206.0 |
| 28 opaque handle argument (baseline for 29) | 73.4 | 42.9 | -41.6% | 137.3 | 111.6 | -18.8% | 49.6 | 49.6 |
| 29 object handle argument | 102.0 | 67.7 | -33.6% | 156.4 | 129.7 | -17.1% | — | — |
| 30 object handle argument, method call | 111.6 | 74.4 | -33.3% | 165.9 | 140.2 | -15.5% | — | — |
| 31 opaque handle return (baseline for 32) | 55.3 | 43.9 | -20.7% | 111.6 | 104.0 | -6.8% | 147.8 | 155.4 |
| 32 object handle return | 111.6 | 99.2 | -11.1% | 171.7 | 158.3 | -7.8% | — | — |
| 33 opaque handle round trip (baseline for 34) | 70.6 | 47.7 | -32.4% | 137.3 | 107.8 | -21.5% | 166.9 | 166.9 |
| 34 object handle round trip | 148.8 | 125.9 | -15.4% | 205.0 | 187.9 | -8.4% | — | — |
| 35 opaque handle in a mixed signature (baseline for 36) | 142.1 | 103.0 | -27.5% | 212.7 | 177.4 | -16.6% | 180.2 | 175.5 |
| 36 object handle in a mixed signature | 177.4 | 137.3 | -22.6% | 230.8 | 199.3 | -13.6% | — | — |

### Cases 37–55: array arguments

| case | attach 2.12 | attach 2.16_01 | change | call 2.12 | call 2.16_01 | change | Affix | AffixNoFast |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 37 sint32[], 8 elements | 144.0 | 84.9 | -41.1% | 219.3 | 163.1 | -25.7% | 215.5 | 230.8 |
| 38 sint32[], 64 elements | 467.3 | 309.0 | -33.9% | 532.2 | 392.0 | -26.3% | 883.1 | 902.2 |
| 39 sint32[], 256 elements | 1447.7 | 953.7 | -34.1% | 1491.5 | 1048.1 | -29.7% | 3175.7 | 3171.9 |
| 40 sint32[], 1024 elements | 5571.4 | 3744.1 | -32.8% | 5527.5 | 3850.0 | -30.3% | 12229.9 | 12505.5 |
| 41 sint32*, 64 elements | 485.4 | 310.9 | -36.0% | 517.8 | 387.2 | -25.2% | 877.4 | 906.9 |
| 42 uint32[], 64 elements | 577.9 | 299.5 | -48.2% | 659.9 | 378.6 | -42.6% | 894.5 | 927.9 |
| 43 uint32[], 256 elements | 1903.5 | 948.0 | -50.2% | 1977.0 | 1049.0 | -46.9% | 3217.7 | 3327.4 |
| 44 uint8[], 256 elements | 1961.7 | 955.6 | -51.3% | 1991.3 | 1026.2 | -48.5% | 3233.0 | 3275.9 |
| 45 uint8[], 1024 elements | 7455.8 | 3941.5 | -47.1% | 7413.9 | 3898.6 | -47.4% | 12475.0 | 13250.4 |
| 46 sint64[], 256 elements | 1486.8 | 1084.3 | -27.1% | 1490.6 | 1188.3 | -20.3% | 3105.2 | 3198.6 |
| 47 double[], 64 elements | 486.4 | 316.6 | -34.9% | 527.4 | 413.9 | -21.5% | 885.0 | 941.3 |
| 48 double[], 256 elements | 1508.7 | 1025.2 | -32.0% | 1510.6 | 1164.4 | -22.9% | 3127.1 | 3277.8 |
| 49 double[] of integral doubles (NV), 64 elements, copied every call | 1047.1 | 864.0 | -17.5% | 1086.2 | 960.4 | -11.6% | 1472.5 | 1488.7 |
| 50 double[] of integers (IV), 64 elements, copied every call | 2351.8 | 2097.1 | -10.8% | 2428.1 | 2254.5 | -7.1% | 1461.0 | 1521.1 |
| 51 string[], 16 elements | 386.2 | 283.2 | -26.7% | 458.7 | 419.6 | -8.5% | 312.8 | 322.3 |
| 52 sint32[] written back, 8 elements | 144.0 | 85.8 | -40.4% | 215.5 | 169.8 | -21.2% | 219.3 | 224.1 |
| 53 sint32[] written back, 64 elements | 473.0 | 299.5 | -36.7% | 522.6 | 413.9 | -20.8% | 890.7 | 909.8 |
| 54 sint32[] written back, 256 elements | 1412.4 | 950.8 | -32.7% | 1489.6 | 1054.8 | -29.2% | 3240.6 | 3224.4 |
| 55 mixed signature (sint32, double[2], string, sint32[4], opaque, uint8[], size_t) | 372.9 | 207.9 | -44.2% | 445.4 | 324.2 | -27.2% | 505.4 | 523.6 |

## Notes

- **Spread between rounds:** for 2.12 (attach and call) and 2.16_01 `call`, the two rounds agreed to within about 2% (median). The first 2.16_01 attach round was slower than the second, by a median of 18% and up to 36%, while 2.16_01 `call` in the same process was stable; the cause is not known. Even taking that slower round, 2.16_01 is faster than 2.12's faster round in every case except attach cases 02, 17, 25, 32 and 34, and `call` case 51.
- **Timer resolution:** Benchmark resolves CPU time to 0.01 s, and the fastest cases (01, 08, 14 and 17–19 for Affix, about 0.3–0.5 s of CPU each) are accurate only to a few percent. Differences of a few ns there are within that.
- **Case 50 (`double[]` of integers):** Platypus takes about 1.2 µs longer per 64-element call than for the same integers stored as doubles (case 49), while Affix takes the same time for both. A likely cause, not verified, is that converting an integer element to a double makes perl upgrade the scalar to store the converted value; the benchmark copies the array every call, so this happens on every call.
- **Single machine:** these are results from one machine and one perl, so other platforms, compilers or a different libffi may differ.

## Reproducing

In a checkout of FFI-Performance, with the version of FFI::Platypus to measure installed (or first in `PERL5LIB`):

```sh
perl Build.PL && ./Build && ./Build affix
FFI_PERFORMANCE_IMPLEMENTATIONS=PlatypusAttach,PlatypusCall \
  taskset -c 3 perl -Mblib bin/ffi-performance-benchmark
FFI_PERFORMANCE_IMPLEMENTATIONS=Affix,AffixNoFast \
  taskset -c 3 perl -Mblib bin/ffi-performance-benchmark
```

The report ends with the Platypus version and the libffi each implementation used, and how the fixture was built. `FFI_PERFORMANCE_CASES=37-55` runs only the array cases. On this machine one run of the two Platypus implementations took 10–14 minutes, and one of the two Affix variants about 20.
