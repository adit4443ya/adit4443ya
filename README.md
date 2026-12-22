```text
ADITYA(1)                 Compiler Engineer's Manual                 ADITYA(1)
```

### NAME

**aditya** — asks loops why they didn't vectorize

### SYNOPSIS

```text
aditya [-O3] [-mattr=+sve,+sme] [--correct | --faster] file.{ll,mlir,f90}
```

### DESCRIPTION

Compiler engineer on the Arm LLVM team at Qualcomm, Hyderabad. Most days that means staring at a loop, then at its assembly, until I know why they disagree about how fast it should be.

The loops are mostly ML and HPC code on AArch64 (NEON, SVE, SME), and the path runs from Triton and MLIR down to the backend. Upstream, I mostly fix things that were broken. In cpu-mlir, I mostly make things faster.

### FILES

<dl>
<dt><code>llvm-project/flang/</code></dt>
<dd>OpenMP <code>LINEAR</code>: privatizers, steps, allocatables, common blocks. USE-renamed arrays. <code>StackArrays</code> inside <code>omp.loop_nest</code>.</dd>
<dt><code>llvm-project/mlir/</code></dt>
<dd>Vector: keep scalable mask dims in <code>FlattenMultiReduction</code>. SCF: write-after-write checks before fusing parallel loops <i>(in review)</i>.</dd>
<dt><code>llvm-project/llvm/</code></dt>
<dd>LoopVectorize: SCEV expansion in <code>SafeUDivMode</code>. AArch64: fold <code>cmpne</code> of a predicated non-zero splat into an <code>AND</code>.</dd>
<dt><code>llvm-project/clang/</code></dt>
<dd>ClangIR: the <code>rdtsc</code> builtin.</dd>
<dt><code>cpu-mlir/</code></dt>
<dd>Triton and PyTorch on Arm CPUs. SME transposes through a ZA tile, vectorized softmax, linear and other activations, outlining SME matmul in separate streaming function, handled vectorization of SVE matmul, all with measured improvements.</dd>
</dl>

All of it: [llvm-project](https://github.com/llvm/llvm-project/pulls?q=is%3Apr+author%3Aadit4443ya) · [cpu-mlir](https://github.com/qualcomm/cpu-mlir/pulls?q=is%3Apr+author%3Aadit4443ya)

### OPTIONS

<dl>
<dt><code>-O3</code></dt>
<dd>On by default. A speedup comes with a median and its variance, or it doesn't come.</dd>
<dt><code>-verify-each</code></dt>
<dd>Every fix ships with the test the reviewer was going to ask for.</dd>
<dt><code>-Rpass-missed=loop-vectorize</code></dt>
<dd>Where most mornings start.</dd>
<dt><code>-fno-fast-math</code></dt>
<dd>Applies to claims as well as floats.</dd>
</dl>

### HISTORY

<dl>
<dt>now</dt>
<dd>Arm LLVM team, Qualcomm.</dd>
<dt>2025</dt>
<dd>Google Summer of Code with <a href="https://github.com/lfortran/lfortran">LFortran</a>: OpenMP worksharing, tasks and teams, then target offload through the C backend.</dd>
<dt>IIT Jodhpur</dt>
<dd>B.Tech CSE '26. Research on parallel graph algorithms, published at ICPP '26 and Euromicro PDP '25.</dd>
</dl>

### BUGS IN ME

- Self confidence is sometimes taken as ego by others. (not my fault though)
- Optimistic in anything that is worth my time.
- Needs flexibility in work-hours with periodical trips, otherwise machine crashes.
- Being dependable.(iykyk)

### REPORTING BUGS

Vectorizers, AArch64 codegen, OpenMP, or a benchmark you don't quite trust: [LinkedIn](https://www.linkedin.com/in/aditya-trivedi-a30b70259/) works best. Reproducers welcome.

### SEE ALSO

[**llvm-patches**(1)](https://github.com/llvm/llvm-project/pulls?q=is%3Apr+author%3Aadit4443ya), [**cpu-mlir**(1)](https://github.com/qualcomm/cpu-mlir), [**gsoc-blog**(7)](https://gsoc-blogs-5vgw.vercel.app), [**portfolio**(7)](https://portfolio-adit-six.vercel.app), [**linkedin**(1)](https://www.linkedin.com/in/aditya-trivedi-a30b70259/)

```text
aditya 2026.12           measure twice, optimize once                ADITYA(1)
```
