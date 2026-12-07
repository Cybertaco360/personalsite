---
title: "GEMM Analysis and Error Correction"
published: 2026-12-07
updated: 2026-12-07
description: "."
cover: "/assets/images/thumbnails/4.png"
coverInContent: false
category: ["cs"]
tags: ["C++"]
lang: "en"
pinned: false
draft: false
comment: true
---

:::warning
This article expresses a **personal** opinion on GEMM.
:::

*"If there's going to be anything to take away from this training session, it's that GEMM is probably the only thing worth knowing, anything else is too complex or you haven't ran into enough walls to understand yet."*

> GEMM stands for "General Matrix to Matrix Multiplication"

### Introduction

Okay, GEMM is probably one of the most important things when it comes to HPC (High Performance Computing), and machine learning since a the majority of what's happening under the hood is just a ton linear algebra matrix multiplication going at it. However, GEMM is perfect under the condition that we have all integers $\in\Z^+$~ since there'd be no worries of there being errors, but computers aren't perfect and "0.1+0.2 doesn't equal 0.3," we got some more interesting solutions considering floating point arithmetics have always been a huge pain in the bums. But if you don't know what GEMM is, it's basically the following equation in pure application form:
$$
\text{GEMM: } 
\forall A \in \mathbb{R}^{M\times K} 
\forall B \in \mathbb{R}^{K\times N} 
\forall C \in \mathbb{R}^{M\times N} \\
\forall \alpha, \beta\in\mathbb{F},
\exist \epsilon\in\mathbb{R}^{M\times N} \text{ s.t.: } \\
C_{new}=\alpha AB + \beta C_{old} + \epsilon
$$
(For the nerds out there trying to correct me, yes theoretically you could use $\mathbb{C}$ in place of $\R$ thus I should use $\mathbb{F}$ to be inclusive but to that I'd tell you to get me an imaginary number first.)

#### Commutativity and the Naive-IJK:Naive-IKJ
Most people probably get the idea of what the commutative axiom states, it's simply:
$$
f(a,b) = f(b,a) \text{ for some operation/operand}
$$
But what is to be noticed is that this doesn't actually apply in computational complexity because it doesn't account for lookup. Most people I'd assume are probably familiar with the concept of $O(f(n))$ that is the worst-case complexity, but on average or what the computational complexity is represented by is using $\theta(f(n))$ and this matters alot because GEMM is matrix multiplication which in full expanded form shows:
$$
\forall i\in[1,M],\quad
\forall j\in[1,N],\quad
C_{ij}=\sum_{k=1}^{K}A_{ik}B_{kj}
$$
(this is given that we are carrying over the same definitions of A, B, and C from earlier and only the basic multiplication part.)
Exact full GEMM notation however is this (same definitions):
$$
(C_{\text{new}})_{ij}
=
\alpha\sum_{k=1}^{K}A_{ik}B_{kj}
+\beta(C_{\text{old}})_{ij}
$$
These are the general methods without considering the looping. So now on an actual implementation of GEMM:
```cpp
for (int i = 0; i < M; i++)
    for (int j = 0; j < N; j++) {
        float sum = 0;
        for (int k = 0; k < K; k++)
            sum += A[i][k] * B[k][j];

        C[i][j] = alpha * sum + beta * C[i][j];
    }
// This is also known as the naive-IJK approach
```
Notice the comment mentioning this, we got back to the idea of complexity lookup for this. Given the three loops and there being 3 variables $i,j,k$, we can initiate lookups using those three loops in 6 difference orders (there are 3!=6 permutations for 3 different elements) and that gives us: *IJK, IKJ, JIK, JKI, KIJ, KJI* but intuitively most of us even from the math would look at IJK, not the rest because of how unintuitively the others seem. However though, that code when described into mathematical form is:
$$
C=\sum_{i=1}^{M}
\sum_{j=1}^{N}
\sum_{k=1}^{K}
A_{ik}B_{kj}e_ie_j^T
$$
this holds an square-matrix multiplication arithmetic complexity of $\theta(n^3)$ while all the other ones also hold that same arithmetic complexity of $\theta(n^3)$!?! (for non-square matrices, use $MNK$ instead of $n$) So why do I bring this up? 

Arithmetic complexity isn't the entirety of complexity since hardware isn't always purely linear lookups. Rather we focus on the difference being in another type of complexity called "cache-line transfer complexity" (ima call this CLTC for short cause lazy). The CLTC between for example a naive-IJK approach as shown and a naive-IKJ approach on square matrices is actually $\theta(n^3):\theta(\frac{n^3}{L})$ where $L$ is the number of elements per cache line (as usual, for non square substitute $n$ with $MNK$ where this time it's actually commutative). Mathematically then you'd assume the two look difference but actually it's rather similar:
The following equation shows *C = naive-IJK = naive-IKJ* where $e_i$ and $e_j$ are standard basis vectors where $e_ie_j^T$ is a $M\times N$ matrix of zeros with a 1 at $(i,j)$ while order still matters:
$$
C_{\mathrm{new}}=
\beta C_{\mathrm{old}}+
\alpha\sum_{i=1}^{M}
\sum_{j=1}^{N}
\sum_{k=1}^{K}
A_{ik}B_{kj}e_ie_j^T \\
=
\beta C_{\mathrm{old}}+
\alpha\sum_{i=1}^{M}
\sum_{k=1}^{K}
\sum_{j=1}^{N}
A_{ik}B_{kj}e_ie_j^T
$$
The result are identical, it's just the changing of loops.

But focusing on the naive-IKJ, that actually has some expansion. Here's the difference what naive-IKJ can provide when expanded:
$$
C_{\text{new}} = \beta C_{\text{old}}+
\alpha\sum_{i=1}^{M}
\sum_{k=1}^{K}
\sum_{j=1}^{N}
A_{ik}B_{kj}e_ie_j^T \\
=\sum_{i=1}^{M}\Bigg[
\sum_{j=1}^{N}
\beta(C_{\mathrm{old}})_{ij}e_ie_j^T
+\sum_{k=1}^{K}\sum_{j=1}^{N}
\alpha A_{ik}B_{kj}e_ie_j^T
\Bigg]
$$
This is still actually called the naive-IKJ approach, just expanded since this doesn't utilize multi-threading, register-blocking, explicity SIMD vectorization techniques so it is still rather naive as it's just numbers being shifted in different orders. However... in implementation we have:
```cpp
for (int i = 0; i < M; i++) {
    for (int j = 0; j < N; j++)
        C[i][j] *= beta;

    for (int k = 0; k < K; k++) {
        const float a = alpha * A[i][k];

        for (int j = 0; j < N; j++)
            C[i][j] += a * B[k][j];
    }
}
// Naive-IKJ with full expansion.
```
Which actually looks much simpler than what the math suggests. (Reminder that a $\sum$ functions nearly identical to a for-loop.)

You might still be wondering why this is faster in memory even though by hand this would be absolute hell to solve, here's the more explicit reason. Suppose a 4x4 matrix in memory, C++ forces the elements belonging in the same row to be adjacent in physical memory. E.g.
$$
B[0][0] \to 0 \\
B[0][1] \to 1 \\
B[0][2] \to 2 \\
B[0][3] \to 3 \\
B[1][0] \to 4 \\
B[1][1] \to 5 \\
B[1][2] \to 6 \\
B[1][3] \to 7 \\
B[2][0] \to 8 \\
B[2][1] \to 9 \\
B[2][2] \to 10 \\
B[2][3] \to 11 \\
B[3][0] \to 12 \\
B[3][1] \to 13 \\
B[3][2] \to 14 \\
B[3][3] \to 15
$$
Any form of IJK ordering will iterate through elements via: *0,4,8,12,1,5,9,13 ..., 11, 15* while IKJ runs through the more convential and standard *0,1,2,3,4...14,15*. Each successive access jumps the N elements in memory. This can cause frequent cache misses for large matrices and actually points out something rather interesting. Most people who learned DSA probably know that "cache look-up is $O(1)$ and is linear time!" which is not exactly true, it's neglible usually but in HPC where nano-seconds are admissable, you conclude with how IKJ aligns its traversal with the physical arrangement of the data, whereas IJK traverses across that arrangement in C++. Notice how I said this is in C++? In fact the funny thing is that we mentioned IKJ is the preferred naive algorithm for GEMM in C/C++ BUT for other HPC languages such as Fortran, JKI is actually the preferred!

#### Error Correction, FP16, FP32, and FP64

GEMM optimization actually has two problems, not just the optimization part. We mentioned earlier how "$0.1+0.2\neq0.3$" and this is actually true (to a certain extent or certain "floating point" XD). Loop ordering was the main part of the previous section, but as we mentioned, the elementes of these matrices are $\R$, not $\mathbb{Z}^+$, thus we must identify the following and first establish what "FP(N)" actually means.

> "FP(N)" stands for Floating Point Precision of N-bits.

| Property    | FP16 | FP32 | FP64 |
| -------- | ------- | ------- | ------- |
| Bytes per element  | 2    | 4    | 8    |
| ~Decimal precision | 3-4     | 7     | 15-16     |
| Elements per 64-byte cache line    | 32    | 16    | 8    |
| Unit roundoff    | $2^{-11}$    | $2^{-24}$ | $2^{-53}$    |

The unit roundoff is defined under the IEEE 754, "a normalized binary floating-point number is represented as:$\quad x=(-1)^s\times 2^{e-b}\times(1.f)_2$". And mathematically, suppose we have some rounding function (suggested by GPT btw cause idk notation): $\operatorname{fl}_p:\mathbb R\longrightarrow\mathcal F_p$, suppose our original matrices were FP32, we can apply this function onto matrices A, B by definition $M_l = \operatorname{fl}_16(M)$ thus we have $A_l, B_l$. Defining residual matrices $\Delta M = M - M_l$. Thus under GEMM if we substitute back into the simpler equation we get:
$$
C_{new}=\alpha(A_l+\Delta A)(B_l+\Delta B)+\beta C_{\text{old}}
$$
And as we mention we want to separate this into the original equation and a remainder/error-term:
$$
C_{\text{new}}=\alpha A_lB_l+\beta C_{\text{old}}+\alpha(\Delta A B_l+A_l\Delta B+\Delta A\Delta B)
$$
And to reinforce the original full naive-IKJ, we have a beautifully long equation for error correction naive-IKJ (generated by GPT cause I'm way too lazy):
$$
C_{\mathrm{new}}\approx\sum_{i=1}^{M}\Bigg[
\sum_{j=1}^{N}\beta(C_{\mathrm{old}})_{ij}e_ie_j^T
+\alpha\sum_{k=1}^{K}\sum_{j=1}^{N}
\Big(
(A_l)_{ik}(B_l)_{kj}\\
+(\Delta A)_{ik}(B_l)_{kj}
+(A_l)_{ik}(\Delta B)_{kj}
\Big)e_ie_j^T
\Bigg]
$$

You might also just be left with one part being confusing on "But aren't we now doing three times as much work by doing 3 FP16 approxmations instead of one final FP32 on the matrix C?" Yes exactly! Instead of performing one high-precision FP32 GEMM, we can potentially perform three low-precision FP16 GEMMs. The exact FLOPS count is non-deterministic without actually experimenting, but do know that the difference is in order of magnitudes between the two methods.

#### Additional ACM Journal Article from UCR
There's this rather interesting article from an ACM journal in 2023 called the "Anatomy of High-Performance GEMM with Online Fault Tolerance on GPUs" by a team from University of California Riverside (UCR) submitted at the ACM ICS (International Conference on Supercomputing), however the thing is that there's actually more than just one type of error being mentioned, the second type is known as the "silent data corruption" which is caused by hardware or execution faults. So... heh we expand onto the original with another term:
$$
\widehat C=\alpha AB+\beta C_{\text{old}}
+\epsilon_{\text{num}}+\epsilon_{\text{fault}}
$$
Granted I'm not going to pretend I know what the whole thing is talking about but TLDR you could correct the matrix without recomputing the entire GEMM e.g.:
$$
C=\widehat C-\delta e_ie_j^T
$$
Where that $\delta$ is some magnitude of corruption. So the paper actually tries to correct this using Algorithm-Based Fault Tolerance (ABFT) and now allegedly the numbers claim to have a $7.62\times$ improvement over any standard naive-implementation.

### Additional Information

For those interested in exploring GEMM beyond what I've covered in this article, the following resources provide more comprehensive explanations of its mathematical foundations, hardware-level optimizations, and error correction techniques:

- [Netlib BLAS Documentation](https://www.netlib.org/blas/) — Reference implementations and mathematical definitions of GEMM and other basic linear algebra operations.
- [OpenBLAS](https://github.com/OpenMathLib/OpenBLAS) — An open-source implementation of optimized BLAS routines, particularly useful for understanding practical GEMM optimizations.
- [IEEE 754 Standard](https://standards.ieee.org/standard/754-2019.html) — The formal standard governing floating-point representation, rounding, and arithmetic.
- [NVIDIA Matrix Multiplication Background](https://docs.nvidia.com/deeplearning/performance/dl-performance-matrix-multiplication/index.html) — An introduction to GPU-based matrix multiplication, memory bandwidth, arithmetic intensity, and hardware acceleration.
- [Anatomy of High-Performance GEMM with Online Fault Tolerance on GPUs](https://dl.acm.org/action/doSearch?AllField=Anatomy+of+High-Performance+GEMM+with+Online+Fault+Tolerance+on+GPUs) — The aforementioned ACM ICS 2023 paper exploring Algorithm-Based Fault Tolerance (ABFT) in GPU-based GEMM.

Do note that this article primarily serves as a collection of my personal interpretations and mathematical derivations following some personal exploration, rather than an exhaustive technical reference. There's significantly more to GEMM optimization, particularly in cache blocking, SIMD vectorization, register tiling, parallelization, and mixed-precision computation, which I haven't covered here so... I digress. :D

#### Meme of the post
<img src="/assets/images/thumbnails/4.png">