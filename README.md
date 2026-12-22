<div align="center">

<img src="./assets/hero.svg" width="100%" alt="Terminal: Aditya Trivedi, compiler engineer on the ARM LLVM team at Qualcomm, Hyderabad" />

<br>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aditya-trivedi-a30b70259/)
[![Portfolio](https://img.shields.io/badge/Portfolio-111111?style=flat-square&logo=vercel&logoColor=white)](https://portfolio-adit-six.vercel.app)
[![GSoC Blog](https://img.shields.io/badge/GSoC_'25_Blog-4285F4?style=flat-square&logo=google&logoColor=white)](https://gsoc-blogs-5vgw.vercel.app)

</div>

<br>

I write compiler code for ARM at Qualcomm. Most days that means staring at a loop, then at its assembly, until I know why they disagree about how fast it should be.

Lately: SVE and SME for ML workloads, plus small fixes upstream in LLVM and MLIR.

<br>

## What I work on

- **AArch64 and vectorization.** NEON, SVE, SME. Backend folds and loop vectorizer fixes. I read IR and assembly until one of us blinks.
- **MLIR and Triton.** I contribute to [cpu-mlir](https://github.com/qualcomm/cpu-mlir), Qualcomm's open-source Triton and PyTorch compiler for Arm, including SME and SVE matmul.
- **OpenMP and Flang.** Lowering fixes in Flang, and Google Summer of Code '25 with [LFortran](https://github.com/lfortran/lfortran): OpenMP 6.0 and GPU offload.
- **HPC research.** Four papers on parallel graph algorithms (ICPP '26, Euromicro PDP '25, two at the HiPC student symposium).

<br>

## Upstream, in `llvm-project`

[10+ merged patches](https://github.com/llvm/llvm-project/pulls?q=is%3Apr+author%3Aadit4443ya+is%3Amerged).

| Area | What I fixed |
|---|---|
| AArch64 | Fold `cmpne` of a predicated non-zero splat into an `AND` |
| LoopVectorize | Expand entry-block SCEVs in `SafeUDivMode` |
| MLIR Vector | Keep scalable mask dims in `FlattenMultiReduction` |
| Flang / OpenMP | `LINEAR` steps, `ALLOCATABLE` iteration variables, common blocks; `StackArrays` and `omp.loop_nest` |
| ClangIR | `rdtsc` builtin |
| In review | MLIR SCF parallel-loop fusion: check WAW and unknown effects before fusing |

<br>

## `aditya.hpp`

```cpp
struct Aditya {
    std::string_view role  = "Compiler Engineer, ARM LLVM @ Qualcomm";
    std::string_view based = "Hyderabad, IN";
    std::array<std::string_view, 8> stack = {
        "C++", "LLVM", "AArch64", "SVE/SME",
        "MLIR", "Triton", "OpenMP", "Fortran"};
    int  llvm_prs_merged   = 10;     // reviewers did the hard part
    int  papers            = 4;      // parallel graph algorithms
    bool vectorized        = false;  // see below
};
```

<br>

## Optimization remarks

```console
$ clang++ -O3 -Rpass-missed='.*' aditya.cpp
aditya.cpp:4:5:  remark: 'congratulate' not inlined: asked "what was the baseline?" first
aditya.cpp:9:3:  remark: SME streaming mode entered 2772 times: hoisted packing out of the k-loop, now 144
aditya.cpp:15:1: remark: claim "it's memory-bound" not hoisted: no roofline drawn yet
aditya.cpp:18:7: remark: call to 'printf' not removed: still my favourite debugger
aditya.cpp:21:1: remark: Fortran kernel not replaced: still fast since 1957
aditya.cpp:23:1: warning: opinions on phase ordering have no users [-Wunused]
1 warning generated.
```

<br>

## Hot takes (mild, defensible)

- `-O3` is a flag, not a personality.
- Read the assembly before you write the blog post.
- A speedup without variance is a vibe. Report the median, mention the drift.
- A fix without a test is a rumour.

<br>

## `git log --oneline` of a normal week

```text
a03e9f2  test: add the case the reviewer will ask about anyway
b2a6f88  fix: it was aliasing (actually this time)
9e07d31  revert: it was not aliasing
4f1c2ab  perf: 6% faster on the benchmark, 0% on everything else
```

<br>

## Contribution graph

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/adit4443ya/adit4443ya/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/adit4443ya/adit4443ya/output/github-contribution-grid-snake.svg" />
  <img alt="Snake eating my GitHub contribution graph" src="https://raw.githubusercontent.com/adit4443ya/adit4443ya/output/github-contribution-grid-snake.svg" width="100%" />
</picture>

<br>

## Say hi

Talk to me about vectorizers, AArch64 codegen, OpenMP, or a benchmark you don't quite trust. [LinkedIn](https://www.linkedin.com/in/aditya-trivedi-a30b70259/) works best.

<br>

<div align="center">

*measure twice, optimize once.*

</div>
