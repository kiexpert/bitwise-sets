# Bitwise Sort Keys in Binary Trees: Structural Rank Encoding and Stable Dyadic Labels

**Will Gi-il Kim (김기일)**
Revision 19, December 2026. Technical note; not peer reviewed.
Rights: BitwiseSets License v1.0 (BSLv1); see the rights statement and unaltered accompanying license.

## Abstract

We present a compact closed form, expressed with count-leading/trailing-zero operations and shifts, for the established relationship between breadth-first slots and in-order ranks in a perfect binary tree. For a tree with 2^k - 1 nodes, the encoding assigns a contiguous interval of unsigned identifiers, with its trailing-one count yielding an inverse mapping. Direct proofs establish the identities for every valid 1<=k<=W-1 in an unsigned word of width W. We derive a fixed-width dyadic normalization that keeps the label of an unchanged structural slot when capacity doubles within the representable domain, while the raw identifier changes predictably. An independent executable oracle confirms the equations on 524,268 nodes across capacities 2^1 through 2^18, including inverse, order and growth identities; 21 additional large-word boundary cases and 12 invalid-input tests passed. A static-layout benchmark measures forward/inverse transforms and equal-value lower-bound lookup; on the one original tested host, the simple Eytzinger search was faster at the median batch average on all three tested sizes. A second-host reproduction reversed the smallest-size comparison. Scalar disassembly shows zero-value guards in the ordinary standard-library wrappers, and no conditional branches in a separate valid-domain-specialized implementation on one compiler/ISA configuration. Neither these results nor the structural proofs establish a new tree bijection, a mutable-set speed advantage, or a general real-time guarantee. We specify a prospective methodology for dynamic ordered data-structure evaluation, considering worst-case insertion, relocation, tail latency and memory locality.

## 1. Scope and notation

Consider a **perfect** binary tree: all internal nodes have two children, leaves have equal depth. Let N=2^k, k>=1, denote array capacity including one unused position in a one-based layout; the represented tree contains exactly N-1 structural slots. Let i in [0,N-2] be a zero-based breadth-first index and n=i+1 its one-based node index. The root is n=1, children are 2n and 2n+1 when in bounds. Let W denote unsigned word width and assume 1<=k<=W-1, so both capacity and raw identifiers fit. We use floor(log2 n) only for the proof; the implementation obtains this from fixed-width leading-zero count.

At depth d=floor(log2 n), write n=2^d+j, 0<=j<2^d. Define remaining height h=k-1-d. The original v18 structural identifier is

    h = clz_W(n) - clz_W(N-1)
    S_N(i) = (n << (h+1)) + ((1 << h)-1)

All shifts are on nonzero, bounded unsigned values. For fixed-width hardware with efficient CLZ/CTZ and shifts, encoding/decoding takes a constant number of word operations. No comparator is used in the transformation. This is a statement about a known structural slot, not about determining the slot for an arbitrary data value.

## 2. Correctness

**Theorem 1 (rank).** S_N(i)=N+r_N(i), where r_N(i) is zero-based in-order rank.

*Proof.* At depth d the j-th node is the root of a subtree of 2^(h+1)-1 slots. Its in-order center has r=(2j+1)2^h-1: the first subtree root follows 2^h-1 slots, with successive roots at a stride 2^(h+1). Substituting n=2^d+j and d+h+1=k gives

    S_N(i) = (2^d+j)2^(h+1) + 2^h-1
           = N + (2j+1)2^h-1
           = N + r_N(i).

Since in-order visitation is a permutation of the N-1 slots, r ranges once over [0,N-2], and raw identifiers range once over [N,2N-2]. Thus they are injective and strictly increase under in-order traversal. QED.

**Theorem 2 (inverse).** For a valid S in [N,2N-2],

    h = ctz_W(~S) = ctz_W(S+1)
    i = (S >> (h+1)) - 1.

*Proof.* The first term of S has at least h+1 low zero bits. The offset sets exactly the h low bits to one, leaving bit h zero. Consequently the trailing-one count is exactly h. Removing the h+1 low bits recovers n; subtracting one yields i. The upper bound S<=2N-2<=2^W-2 ensures S+1 is nonzero and fits. QED.

Capacity is recoverable from floor(log2 S)=k and hence N=2^k for valid identifiers. The value 2N-1 is not a valid slot; zero, non-power-of-two capacity, and out-of-range indices are outside this theorem. A raw decoder should check its domain before shifting. C/C++ CLZ or CTZ builtins require care for zero. The arithmetic identities require no comparator or tree-dependent path traversal once the structural slot is known. Conditional machine instructions depend on implementation, compiler and target; valid-domain specialization is demonstrated in Section 6.1. This is not branch-freedom for validation, memory allocation, value search or error handling.

### Table 1. Corrected N=16 in-order table

The binary value now corresponds to the BFS index in the same row. The original document mixed the row ordinal's binary key with the enumerated node: although both order columns agreed, their displayed binary field did not consistently correspond to that node. The corrected table follows Theorem 1.

| Rank | BFS index | Sort ID | Binary |
|---:|---:|---:|---:|
| 0 | 7 | 16 | 10000 |
| 1 | 3 | 17 | 10001 |
| 2 | 8 | 18 | 10010 |
| 3 | 1 | 19 | 10011 |
| 4 | 9 | 20 | 10100 |
| 5 | 4 | 21 | 10101 |
| 6 | 10 | 22 | 10110 |
| 7 | 0 | 23 | 10111 |
| 8 | 11 | 24 | 11000 |
| 9 | 5 | 25 | 11001 |
| 10 | 12 | 26 | 11010 |
| 11 | 2 | 27 | 11011 |
| 12 | 13 | 28 | 11100 |
| 13 | 6 | 29 | 11101 |
| 14 | 14 | 30 | 11110 |

## 3. Growth and stable normalized structural labels

**Lemma 3.** For the same structural slot i after doubling capacity, provided both N and 2N fit the proved domain (k<=W-2),

    S_(2N)(i) = 2*S_N(i)+1.

*Proof.* Depth and one-based index remain unchanged, while h increases by one. Substitute directly in the encoding. Equivalently r_(2N)=2*r_N+1. QED.

This corrects an ambiguity in v18: raw identifiers are **not** identical after growth. For example the root in N=16 has S=23; in N=32 it has S=47. Relative order survives, but stored raw IDs need a capacity-aware interpretation or remapping. The unchanged physical array index does not imply unchanged raw sort ID.

**Proposed extension (author review).** Represent the fractional coordinate (r+1)/N as an unsigned W-bit dyadic label

    K_W(i,N) = (r_N(i)+1) << (W-k)
             = (2j+1) << (W-d-1).

For an existing slot, doubling replaces numerator r+1 by 2(r+1) and denominator N by 2N; K is therefore unchanged. K uniquely orders all slots at a given capacity, remains nonzero, and needs only fixed-width integer arithmetic. The inverse at known capacity is

    r = (K >> (W-k))-1
    i = inverse_S(N+r).

Reject K not divisible by 2^(W-k), the lattice spacing for that capacity, or K outside (0,2^W). This is a stability guarantee for unchanged **structural positions** under height growth. A value moved by rebalancing has a different slot and may obtain a different label; labels are not permanent element identities. At fixed finite word width there is a finite number of intermediate positions between two labels, so arbitrary endless insertion without relocation/relabeling is not claimed. This normalized form is an independently derived revision proposal, not a claim of novel priority over earlier order-maintenance literature.

## 4. From a structural transform to a mutable ordered set

The structural mapping allows a flat array to represent a tree without storing explicit parent/child pointers. A sorted list of values can be assigned to the slots in in-order order. For a fully occupied tree, direct lookup by known slot is O(1), comparison-based search is O(log N) comparisons, and an in-order traversal costs O(N) time. These statements depend on the perfect layout and on value order having been established. For a sparse tree, actual occupancy, height, deletion protocol and traversal need explicit definitions.

There are two distinct array layouts: breadth-first (left/right child arithmetic is simple but in-order traversal is nonsequential) and in-order (rank-contiguous range scans; child address is obtained through inverse/forward structural conversion). The encoding itself does not transform physical layout. Cache locality is an empirical hypothesis dependent on the chosen representation, payload width, occupancy, processor and workload.

A mutable ordered set additionally needs comparison semantics or a separate order-preserving encoding of *data values*, vacancy handling, duplicate policy, insertion, deletion, resize, and iteration rules. Pure structural encoding cannot determine the order of arbitrary comparable payloads. One-sided insertions can fill successive deep positions and exhaust capacity while many other slots remain unused. Rebuilding a flat representation can relocate values and cost at least linear work in the amount of data copied or visited. Amortized O(1) capacity-management cost is possible for geometric reallocation when each growth follows enough successful operations, but it does not imply per-operation O(1), no memory copy, or a realtime latency bound under arbitrary input. A no-copy growth policy would require a separately defined segmented allocator or reserved storage and evidence of its access costs.

Potential monotonic-ingestion acceleration and periodic rebuild should be described as separate engineering methods, with explicit queue visibility and ordering invariants. A set that accepts buffered elements must make size, contains, key lookup, remove, traversal and duplicate semantics consistent in every state. An active iterator policy must state whether mutation is rejected, snapshot-isolated, or observed live. Amortized rebuild gains do not justify hidden tail latency or missed real-time deadlines. A general-purpose set claim requires a validated implementation satisfying these invariants.

## 5. Verification of the public equations

The accompanying independent Python oracle constructs in-order visits using recursive child traversal, rather than using the proposed rank expression to generate reference order. At every visited slot it checks rank equality, inverse equality, normalized inverse, raw growth identity, and stable normalized label. The executed command was:

    python3 -S verify_sortkeys.py --test

Observed result:

| Check | Count | Result |
|---|---:|---|
| Perfect-tree nodes, capacities 2^1 ... 2^18 | 524,268 | all pass |
| Growth pairs for same slots, N -> 2N | 524,268 | all pass |
| Selected boundary cases at k=31,62,63 | 21 | all pass |
| Invalid-domain rejection cases | 12 | all pass |

Counts describe formula checks, not independent statistical samples. The proofs cover every valid 1<=k<=W-1, while the independent oracle confirms capacities up to 2^18 and selected large-word boundary cases. Python integers are unbounded; the explicit 64-bit guards do not certify generated C++/Kotlin machine code or CPU cycles. The original v18 reported zero mismatches through N=2048 for its historic Kotlin tests; the original execution log was not supplied as part of the public PDF. Our oracle is a fresh independent implementation of the published equations, not a replay of that historic test or a benchmark of the private SDK. Full dynamic-container performance results are **not measured** and are not claimed.

## 6. Bounded static operations benchmark

We measured the validated public structural equations in C++20, plus an independently coded baseline comparing ordinary sorted-array lower-bound search with a simple breadth-first (Eytzinger) lower-bound search. These are **static prebuilt arrays**, not the author's dynamic SDK or a hybrid queue implementation. The benchmark was designed to separate the cheap structural transform from value lookup rather than compare those different operations as if interchangeable.

The arrays hold the same 64-bit unsigned keys 1,3,...,2m-1, where m equals 2^k-1 (the slot count, distinct from node index n) and k is 12,16 or 20. The sorted array stores m keys; the breadth-first array stores m keys plus one unused 64-bit slot. Both implementations return the first key >= query, or the same sentinel for no match. Query generation uses C++ mt19937_64 with fixed seed 0x574b5f3230323631 XOR k; each trace contains 65,536 pseudo-random integral queries in [0,2N-1] and independently generated pseudo-random structural indices in [0,m-1]. Modulo reduction can introduce bias for non-power-of-two domains. Exact oracle comparisons for all 196,608 queries passed in each layout; encode/inverse returned matching indices for all 196,608 indices. Exact hit counts across sizes were respectively 32,619, 32,813, and 32,870. Input trace FNV-1a 64-bit checksums (little-endian index/query pairs) were 4ba736c866762ed7, 56be1a1c02770871, and ff4be54d2a3ba229. This is a reproducibility trace checksum, not a cryptographic integrity claim.

Original host, as recorded contemporaneously: Intel Xeon Platinum 8573C, x86-64 Linux 6.18.64, nine available logical processors, benchmark process affinity CPU0 via taskset. Compiler GCC 14.2.0 (Debian 14.2.0-19), flags -std=c++20 -O3 -Wall -Wextra -Werror; no optional ISA-specific flags. Raw host-command logs from the initial timing run were not archived. A separately captured reproduction-host file (host-reproduction.txt) records matching kernel/CPU/compiler strings and CPU0 affinity; lscpu was unavailable in this cloud environment. It is not a retroactive raw log of the original timing run. Cloud-host scheduling, power/frequency, CPU temperature and cache sharing were not controlled or measured. Code uses steady_clock around one complete query batch and checks the result checksum after each batch. Three untimed warm-up passes per operation, then 31 timed batches per operation and size; operation order shuffled reproducibly for each repetition (fixed Fisher-Yates seed). Each method replays the same 65,536-element trace 34 times. Both lookup implementations are branchy; especially at 4,095 slots, predictor learning of repeated queries can influence timing. The batches are repeated warm data/query observations, not independent traffic distributions. Array creation, trace creation and correctness checks are outside the timed window. Memory sizes for the sorted arrays are 32,760, 524,280 and 8,388,600 bytes; Eytzinger adds eight bytes.

Table 2 reports the p50 (median) and nearest-rank p95 (30th of 31) of **batch-average latency** (elapsed nanoseconds divided by 65,536). It is not the per-operation tail-latency distribution, and no comparison counts, allocation cost or hardware counters are inferred from these timings.

| Slots | Operation | Batch mean p50 (ns/op) | Batch mean p95 (ns/op) |
|---:|---|---:|---:|
| 4,095 | encode | 1.81 | 2.98 |
| 4,095 | eytz_lookup | 68.72 | 93.71 |
| 4,095 | inverse | 0.80 | 2.56 |
| 4,095 | sorted_lookup | 76.65 | 129.47 |
| 65,535 | encode | 1.90 | 3.64 |
| 65,535 | eytz_lookup | 90.73 | 165.57 |
| 65,535 | inverse | 0.93 | 1.83 |
| 65,535 | sorted_lookup | 125.60 | 257.76 |
| 1,048,575 | encode | 2.09 | 7.48 |
| 1,048,575 | eytz_lookup | 157.15 | 251.67 |
| 1,048,575 | inverse | 1.45 | 4.27 |
| 1,048,575 | sorted_lookup | 294.26 | 440.61 |

On the original host, the median sorted/Eytzinger lookup ratios were approximately 1.12x at 4,095 slots, 1.38x at 65,535 slots, and 1.87x at 1,048,575 slots. A reviewer independently reported a fresh run on a busy shared x86-64 VM using GCC 13.3.0 without affinity pinning. The corresponding ratios were 0.81x, 1.40x and 1.61x at those same sizes, respectively (reviewer-reported ratios only; raw second-host timing data are not included). At 4,095 slots this reversed the comparison: the sorted array was faster. The smallest-size advantage is unstable relative to host and trace variance, not a reproducible speed claim; no statistical significance is established. These observations are consistent with the importance of machine and layout choice in prior Eytzinger research [2], but they do not isolate a benefit of the Sort ID encoding itself. Both lookup implementations are simple branchy baselines, without tuned branchless search or software prefetch. The encode/inverse numbers are compiler-optimized loop throughput including indexed input and checksum accumulation, not isolated instruction latencies. No universal superiority, hard deadline, sustained mobile performance or mutable-set update throughput is supported. A proper static-layout study would include matched branchless/prefetch variants, fresh query traces, different occupancy and payload widths, cold and warm caches, multiple hardware targets and measured counters.

Full source, the unchanged historical 372 timed-batch CSV rows and original validation lines are included. Raw historical CSV SHA256 2b72437b98a5100bd95ab0ef32bc687e96093f38eb3c560ec7317de9f86ed02c. The exact original timing source is archived as benchmark-original.cpp, SHA256 5af2e167a1471c1dafcfd2f1fcc7911f3582f637e722210be454dee9323a3026. The revised benchmark.cpp corrects the independent lookup sum guard and invalid-argument exit; the measured kernels and trace are unchanged. Its --test output is byte-identical to the original benchmark-validation.txt (SHA256 7c2d30376117563181362cf6cea52f982a700b867cebfee92f38eec5cccf1702). The historical timing CSV is not a new run of the revised source. Reproduction:

    g++ -std=c++20 -O3 -Wall -Wextra -Werror benchmark.cpp -o benchmark
    taskset -c 0 ./benchmark --test
    taskset -c 0 ./benchmark --run > benchmark-fresh.csv 2> benchmark-fresh-validation.txt
    python3 -S summarize_benchmark.py --csv benchmark-fresh.csv
    python3 -S summarize_benchmark.py --csv benchmark-results.csv

Choose a permitted CPU if CPU0 is not available. Repeated timing measurements will vary; deterministic trace checksums and reference correctness should not. No private SDK source or data is included.

### 6.1 Scalar code generation under an explicit domain

For a separate reproduction, GCC 14.2.0 on generic x86-64 with the flags above compiled non-inlined scalar wrappers of the ordinary benchmark functions. The standard-library countl_zero/countr_one operations have defined zero/all-one behavior; the emitted scalar encode and inverse wrappers contained respectively two and one conditional zero guards (je). They are not literally branchless machine code, even though these guard outcomes are fixed for valid inputs. The inlined timed loop was not inspected as a separate machine-code kernel.

A GCC-specific variant, not the timed benchmark, uses __builtin_clzll on nonzero n and N-1 and __builtin_ctzll on nonzero ~S. The stated valid-input domain guarantees these preconditions; calling this unchecked variant outside that domain is not supported. The actual emitted scalar listings contain bsr/xor/shift/lea for encode and not/tzcnt/shift/lea for inverse, with no conditional branches or calls (see disassembly-listings.txt, which also records the ordinary wrappers). Independent equivalence to the ordinary formula was tested on 524,268 slots and 21 selected 64-bit boundary cases, all passing. This is compiler/target-specific code generation evidence, not guaranteed assembly on other architectures, a performance measurement of the specialized variant, or a whole-container branchlessness claim.

    g++ -std=c++20 -O3 -Wall -Wextra -Werror disassembly_probe.cpp -o probe
    ./probe
    g++ -std=c++20 -O3 -Wall -Wextra -Werror -c disassembly_probe.cpp -o probe.o
    objdump -d -M intel --disassemble=wk_encode_scalar probe.o
    objdump -d -M intel --disassemble=wk_inverse_scalar probe.o
    objdump -d -M intel --disassemble=wk_encode_precondition probe.o
    objdump -d -M intel --disassemble=wk_inverse_precondition probe.o

## 7. Dynamic-container experimental plan (not yet measured)

An exactly pinned and independently validated implementation with reproducible builds is a prerequisite. Use differential correctness against `std::set` (C++), `TreeSet` (JVM/Kotlin), and an independently checked sorted sequence. Every operation's return value, membership, cardinality, sorted order, lower bound, and duplicate/deletion behavior must agree. Verify resize, tombstones, full/deep sparse paths, extrema, invalid data, custom comparators, iterator mutation, and resource exhaustion. Use fixed random seeds, exhaustive small traces, and adversarial monotonic/alternating traces. Timeouts, crashes, omitted results and failed assertions count as failure, never as skipped successful benchmarks.

Benchmark only after correctness passes. Separate primitive structural conversions from whole-container operations; benchmark the transform against a straightforward rank formulation, direct in-order rank, and compiler-generated code, not an entire pointer-based search. For container comparison use equivalently tuned `std::set`, sorted vector + binary search, Eytzinger-layout search for read-mostly data, heap/partial selection for priority-only workloads, and an appropriate dynamic flat/tree comparator. Match semantics, key width, payload, memory budget and initial size; use separate benchmarks for prebuilt/bulk and fully dynamic operations.

Workloads: N in [2^8,2^12,2^16,2^20] where memory allows; uniform random keys, ascending, descending, clustered/skewed, duplicate-heavy; 90% read/10% update, 50/50, 10/90; range scans of 1,16,256,4096, and bounded top-K at K=8,32,128. Reserve a separate cold-start and long-run churn/resize experiment. Fixed trace generation and oracle checks occur outside timed section, but copies, resize, rebuild, allocation, and mandatory flush resulting from the measured operation remain inside. Report warm-up, independent repeated trials, randomized algorithm order, CPU affinity and clock/thermal policy, compiler flags and standard library, CPU/JVM details, OS, input trace SHA256, peak memory, allocations, p50/p95/p99/max event latency, throughput and branch/cache counters if available. A mobile claim requires sustained device measurement rather than extrapolation from x86.

Introduce a monotonic-queue vs baseline ablation after both are correct. Report exact flush frequency, worst-case latency, buffer growth and ordering invariants; avoid comparing queue-only acceptance against fully searchable/ordered state. Compare matched outputs and publish distribution, not only the fastest case. Disassemble the actual kernel for each ISA/compiler to establish whether branches, compare/set instructions, CLZ/CTZ and shifts are emitted. No universal or 'fastest' assertion without matched measurements.

### Candidate priority workload in speech analysis (research applicability)

An acoustic pipeline may maintain bounded ephemeral candidates with a verified scalar priority, deterministic tie-breaker and explicit expiry. The structural ordering transform could support a fixed-size rank-addressed cache when priorities already map to slots or a fixed quantized lattice. It does not calculate acoustic similarity, separate sound sources, infer identities, or assign speech to a source. A small bounded top-K array/heap may be simpler and faster than maintaining a fully mutable ordered set. Compare on identical numeric synthetic candidate updates with K and memory fixed, validating exact winner/tie/expiry order and latency before integration. If priorities change, remove/reinsert or update under a correctness-proven policy; never promote a dropped candidate to an actual speech result. No private audio, text, voice embeddings, or location inputs are needed for this microbenchmark. Production deployment depends on verified SDK correctness, explicit licensing terms and separate product resource tests.

## 8. Related work and limitations

The underlying address mapping is established prior art. In RFC 7574, Section 4.2, leaf bin addresses are even integers and a parent address is the arithmetic mean of its two children [5]. For a complete binary hierarchy these rules imply the same zero-based dyadic in-order position (2j+1)2^h-1; our raw ID is that position offset by N. Fich, Munro and Poblete [6], Section 3, give an explicit bit permutation for converting sorted positions to breadth-first positions of a binary search tree. Berney et al. [7], Section III-A, use this established permutation for perfect implicit layouts and develop parallel in-place construction of related static search structures. The mathematical contribution of this technical note is the particular compact closed form with CLZ/CTZ, a direct proof in the stated unsigned domain, and the explicit distinction between the raw capacity-dependent key and fixed-width normalized slot coordinate. We do not claim a novel in-order bijection, a first use of bit operations for this transformation, or novelty of dyadic subdivision.

Khuong and Morin's study compares sorted, breadth-first/Eytzinger and other array layouts for comparison-based search on multiple processors [2]; it is the direct static-layout experimental baseline. Bender, Demaine and Farach-Colton study dynamic search trees and locality with explicit update and scan costs [3]. Itai, Konheim and Rodeh's sparse-table priority queues [8] address density and reconfiguration of sorted arrays, rather than this static slot transform. Dietz and Sleator's work [4] and Bender et al.'s simplified algorithms [9] address maintaining relative order under insertions and deletions, and distinguish order queries from list labeling/file maintenance. A fixed dyadic slot label alone does not solve the general dynamic-order problem: comparisons, physical movement and relabeling are distinct costs. These are essential precedents for any future mutable-set analysis and no superior dynamic update bound is claimed.

Limitations: perfect-tree domain only; structural slot labels are not data-value ranks under arbitrary mutations; static-layout timing evidence is from one original shared host and separately reported second-host ratios, with no proven dynamic-container cache advantage or hard real-time update guarantee; no independently validated dynamic SDK benchmark. The scalar code evidence is compiler/target-specific and does not establish a branchless application implementation. A future independently validated implementation and dynamic performance study should retain these proof and implementation claims as separately falsifiable hypotheses.

## 9. Conclusion

The original v18 closed-form structural Sort ID is a bijection from perfect-tree breadth-first slots to their in-order ranks up to a capacity offset. Its inverse is determined by trailing ones. Growth predictably changes raw identifiers, while a fixed-width dyadic representation fixes existing slot labels. The independent executable reference confirms all tested algebraic identities, and the static benchmark supplies reproducible transform and lookup throughput on one host. These identities and scoped measurements provide a basis for studying compact ordered structures, not novelty of the established tree-index mapping or evidence of a real-time general-purpose sorting engine. Further data-structure correctness and matched dynamic performance validation are necessary.

## Acknowledgments

The original WkBitwiseSortSet idea and v18 formulation are attributed to Will Gi-il Kim. The original note acknowledged Dr. DeepToHyde (GPT) for research assistance. This revision also used AI-assisted mathematical verification, test construction, writing and independent reproducibility review. The human author is responsible for the final scientific content; AI assistance is not authorship.

## References

1. Will Gi-il Kim, *Branchless Sort Keys in Binary Trees: Towards a General Theory of Cache-Efficient Sets*, v18, 2025, original author publication in public repository, [exact original PDF](https://github.com/kiexpert/bitwise-sets/blob/f645e43b545597e0e291e68f1f7b591f1b9b4a41/docs/WkBitwiseSortSet-v18.pdf). SHA256 18b272586d2672ef2f71db9678c405c3bab36337be8a115bda75e2abbc457a83.
2. Paul-Virak Khuong and Pat Morin, *Array Layouts for Comparison-Based Searching*, [research paper](https://arxiv.org/abs/1509.05053), [author experiments](https://cglab.ca/~morin/misc/arraylayout-v2/).
3. Michael A. Bender, Erik D. Demaine, Martin Farach-Colton, *Cache-Oblivious B-Trees*, SIAM Journal on Computing 35(2), 2005, pp. 341–358, [author copy](https://erikdemaine.org/papers/CacheObliviousBTrees_SICOMP/).
4. Paul F. Dietz and Daniel D. Sleator, *Two Algorithms for Maintaining Order in a List*, STOC 1987, pp. 365–372, [DOI](https://doi.org/10.1145/28395.28434); [author technical report, 1988](https://www.cs.cmu.edu/~sleator/papers/maintaining-order.html).
5. A. Bakker, R. Petrocco, and V. Grishchenko, *Peer-to-Peer Streaming Peer Protocol (PPSPP)*, RFC 7574, July 2015, [Section 4.2](https://www.rfc-editor.org/rfc/rfc7574.html#section-4.2).
6. Faith E. Fich, J. Ian Munro, and Patricio V. Poblete, *Permuting in Place*, SIAM Journal on Computing 24(2), 1995, pp. 266–278, [DOI](https://doi.org/10.1137/S0097539792238649).
7. Kyle Berney, Henri Casanova, Alyssa Higuchi, Ben Karsin, and Nodari Sitchinava, *Beyond Binary Search: Parallel In-Place Construction of Implicit Search Tree Layouts*, IPDPS 2018, pp. 1070–1079, [DOI](https://doi.org/10.1109/IPDPS.2018.00116), [author copy](https://henricasanova.github.io/files/papers/berney_ipdps2018.pdf).
8. Alon Itai, Alan G. Konheim, and Michael Rodeh, *A Sparse Table Implementation of Priority Queues*, ICALP 1981, LNCS 115, pp. 417–431, [DOI](https://doi.org/10.1007/3-540-10843-2_34).
9. Michael A. Bender, Richard Cole, Erik D. Demaine, Martin Farach-Colton, and Jack Zito, *Two Simplified Algorithms for Maintaining Order in a List*, ESA 2002, LNCS 2461, pp. 152–164, [DOI](https://doi.org/10.1007/3-540-45749-6_17), [author copy](https://people.csail.mit.edu/edemaine/papers/DietzSleator_ESA2002/paper.pdf).

Rights: Copyright © 2025 Will Gi-il Kim (bitWisdomK), original notice as required by the [BitwiseSets License v1.0 (BSLv1)](https://github.com/kiexpert/bitwise-sets/blob/f645e43b545597e0e291e68f1f7b591f1b9b4a41/LICENSE.txt). The author expressly applies those existing, unaltered license terms to this manuscript as associated documentation and to the public-reference reproduction package. Educational and non-commercial use, copying, modification and distribution are permitted subject to the license conditions; academic research and publication are permitted with proper attribution and inclusion of the license. Commercial use during the existing restriction window requires the author’s express written permission. Commercial use becomes automatically permitted two (2) years after the official release date of each module unless otherwise extended by the author, as stated in the original license. This statement establishes neither a new release date nor an extension of any restriction, nor a license to any private commercial SDK. All redistributions must include the unaltered license and its original copyright notice; the companion package contains LICENSE.txt verbatim. Commercial licensing inquiries: [kiexpert@kivilab.co.kr](mailto:kiexpert@kivilab.co.kr) (as listed in the existing public license). The complete license text governs.
