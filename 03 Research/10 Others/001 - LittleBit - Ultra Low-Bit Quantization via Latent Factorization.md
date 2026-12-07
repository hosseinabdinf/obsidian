---
topic: machine learning
date: "2025"
link: "[here](https://arxiv.org/abs/2506.13771)"
file: "[[2025-NeurIPS-LittleBit Ultra Low-Bit Quantization via Latent Factorization.pdf]]"
tags:
  - ML
  - LLM
  - Optimization
---
---
# Summary

**Paper.** Banseok Lee, Dongkyu Kim, Youngcheon You, and Youngmin Kim (Samsung Research). The local PDF identifies the venue as NeurIPS 2025 and is stamped arXiv:2506.13771v5, 5 February 2026. Section, equation, and table references below refer to that copy. [Authors' code](https://github.com/SamsungLabs/LittleBit)

## 1. Problem

LLM weight storage limits which devices can run a model. Encoding each original weight in one bit still leaves one stored value per weight, and stronger compression can sharply hurt language modeling. LittleBit reduces both the number of stored coefficients, through low-rank factorization, and their precision, by storing the factors as signs. Its target is as low as 0.1 **effective bits per original weight** in the compressed linear layers.

## 2. Main Contribution

- Replaces a dense Transformer weight matrix with the sum of two low-rank paths. Each path uses two binary sign matrices and learned FP16 scaling along the input, output, and latent axes.
- Introduces **Dual-SVID** (Dual Sign-Value-Independent Decomposition) to initialize the signs and scales from the original weights. A parallel **Residual Compensation** path starts from the primary path's reconstruction error, and both paths are then trained jointly.
- Reports a better perplexity–compression trade-off than STBLLM on most of the sub-1-bit comparisons in Table 1. The revision also reports an A100 kernel benchmark and whole-model decoding throughput for Llama 2 7B.

## 3. Main Techniques

- Truncated SVD supplies the starting low-rank factors. Separate rank-one approximations of the two factors' magnitude matrices supply the input and output scales and a latent scale that weights each rank component.
- Quantization-aware training (QAT) keeps continuous factors as trainable parameters, uses their signs in the forward pass, and propagates gradients through binarization using SmoothSign. The full-precision checkpoint acts as a teacher for both output distributions and intermediate representations.
- At inference, each path evaluates two smaller products with binary **weights** and three broadcast scales. The CUDA kernel packs signs into 32-bit words and implements multiplication by a sign through FP16 sign-bit operations, with floating-point accumulation. This is weight compression with mixed-precision computation.

## 4. Threat Model and Assumptions

This is a model-compression method. It assumes access to the pretrained weights, a teacher model, data for distillation, and training compute. Compression quality depends on how well a chosen rank and sign-and-scale structure approximate each layer after training. The latency results depend on suitable kernels, hardware, and workload. The work makes no cryptographic confidentiality or robustness claim.

## 5. Important Qualifications

- **Layer BPW and model storage measure different things.** Appendix D counts packed signs and FP16 scales for the compressed projection. Table 3 includes FP16 components such as embeddings and the language-model head. Thus 0.1 BPW does not imply 160× compression of an entire FP16 model. Model weight storage also excludes runtime costs such as KV cache and workspaces. Table 3 includes 70B storage figures and Table 13 tests 70B-like shapes, but the main quality evaluation stops at 32B and Appendix I reports resource constraints for 70B QAT.
- **Quality still falls at extreme compression.** The paper identifies 0.3–0.55 BPW as a practical trade-off in its experiments. Table 1 shows a sharper perplexity increase from 0.3 to 0.1 BPW, and OneBit and BinaryMoS have lower perplexity than LittleBit at 1 BPW on the reported models. The comparison with STBLLM is a comparison of trained compression methods at stated budgets, with LittleBit using QAT and STBLLM using post-training quantization.
- **Residual gains are empirical.** Table 5's fixed-learning-rate OPT-1.3B ablation favors the residual path at 0.3–1.0 BPW, but at 0.1 BPW gives 60.011 PPL with the residual versus 48.512 without it. Appendix A gives motivation for separate approximation errors, without a general guarantee that the two-path design improves final error at equal storage. The second branch duplicates the input and output scales, so equal budget requires adjusting the ranks accordingly.
- **KV cache savings are estimated.** Figure 5 and Table 4 describe storing latent K/V vectors before expansion. The Llama 2 7B estimate is `4096 / 192 ≈ 21.3×` at 0.1 BPW. This is a dimension ratio, and a deployment must account for the stored latent vectors from both paths, cache precision, and integration with attention and positional encoding. Appendix B.3 also raises K/V ranks for grouped-query models, so the estimate is configuration-specific.
- **Kernel BPW labels need care.** Table 13 benchmarks the primary path. For its 70B MLP-like shape at `r = 640`, Appendix D gives about 0.103 BPW for one path and 0.206 BPW for two paths of that rank. The 11.6× result therefore describes the single-path kernel configuration, separate from the two-path BPW used for the quality comparisons. Appendix H.3 reports a separate model-level benchmark.

## 6. Evaluation Setup

**Quality.** OPT, Llama, Llama 2, Llama 3, Phi-4, and QwQ models span 1.3B–32B parameters. The primary metric is WikiText-2 perplexity (lower is better). Appendix C adds C4 and Penn Treebank. The authors also measure zero-shot accuracy on WinoGrande, OpenBookQA, HellaSwag, BoolQ, ARC-Easy, ARC-Challenge, and PIQA. The QAT run uses WikiText-2 and selected C4 data, sequences of 2,048 tokens, five epochs, Adam, cosine decay, and 2% warmup. Appendix G reports approximately one billion token exposures across the five epochs under the Llama 2 7B tokenizer, four H100 GPUs for most models, and 32 A100 GPUs for QwQ-32B. Grouped-query models use a 4× multiplier on the default K/V ranks in the main results.

| Result | LittleBit | Reference in the local PDF |
| --- | --- | --- |
| Llama 2 7B, WikiText-2 | 10.47 PPL at 0.55 BPW and 15.92 at 0.10 BPW | Table 1. FP16 5.47, STBLLM 30.67 at 0.55 and 19.17 at 0.70 |
| Llama 2 7B, mean zero-shot accuracy | 45.20% at 0.30 BPW | Table 2. FP16 62.97%, STBLLM 35.78% at 0.30 |
| Llama 2 13B, weight storage | 0.84 GB at 0.10 BPW | Table 3. 26.06 GB FP16, about 31× larger |
| A100, batch-one 70B MLP-like primary kernel | 0.0249 ms at the nominal 0.10 BPW setting | Figure 6 and Table 13. 0.2882 ms PyTorch FP16 baseline, 11.57× ratio |
| A100, Llama 2 7B decoding | 203.20 tok/s for 128 new tokens and 185.39 tok/s for 256 at 0.10 BPW | Table 14. FP16 82.56 and 78.16 tok/s, giving 2.46× and 2.37× respectively |

Table 14 averages ten runs and accelerates linear layers with the custom kernel while retaining FP16 implementations for other modules such as attention and layer normalization. These numbers characterize the authors' reported decoding setup. They do not measure prefill or establish the same speedup for every model, context length, or device.

---
# Main Scheme

## LittleBit factorization, initialization, and inference

### 1. Notation

| Symbol | Role |
| --- | --- |
| $W\in\mathbb{R}^{d_{\rm out}\times d_{\rm in}}$ | Original dense weight matrix |
| $X\in\mathbb{R}^{s\times d_{\rm in}}$ | A batch of $s$ token vectors |
| $U_s, V_s$ | Signs of continuous factors, with shapes $d_{\rm out}\times r$ and $d_{\rm in}\times r$ |
| $h,g,\ell$ | FP16 output, input, and latent scales of lengths $d_{\rm out}$, $d_{\rm in}$, and $r$ |
| $j\in\{\mathrm{pri},\mathrm{res}\}$ | Primary or residual path, with separate factors and scales |

### 2. Initialize and train

1. Take a truncated SVD and write $W\approx U'V'^\top$. Initialize the continuous primary factors with $U',V'$ and take their signs in the forward pass.
2. Fit $|U'|\approx h_0\ell_{u,0}^\top$ and $|V'|\approx g_0\ell_{v,0}^\top$ with separate rank-one approximations. Initialize $\ell_0=\ell_{u,0}\odot\ell_{v,0}$, which combines the two latent magnitudes for each factor pair.
3. Form the initial primary approximation $\widehat W_{\rm pri,0}$. Apply the same initializer to $W-\widehat W_{\rm pri,0}$ to obtain the residual branch. During QAT, both branches learn jointly, with objective $L_{\rm out}+10L_{\rm inter}$, where $L_{\rm out}$ matches teacher output distributions via KL divergence and $L_{\rm inter}$ matches hidden representations via MSE.
4. SmoothSign uses `sign(x)` in the forward pass. Appendix B.2 describes the backward proxy as the **derivative** of $\tanh(100x)$, namely $100\operatorname{sech}^2(100x)$. Section 4.1 also contains wording that calls $\tanh(100x)$ itself the gradient. Follow the appendix when reading the method, and verify against the implementation if reproducing it.

### 3. Evaluate the packed projection and account for storage

For each branch, the effective matrix is $\widehat W_j=\operatorname{diag}(h_j)U_{s,j}\operatorname{diag}(\ell_j)V_{s,j}^\top\operatorname{diag}(g_j)$. Evaluate it without forming the dense matrix:

$$
Y_j=\bigl(((X\odot g_j)V_{s,j})\odot\ell_j\bigr)U_{s,j}^\top\odot h_j,
\qquad Y=Y_{\rm pri}+Y_{\rm res}.
$$

Here $\odot$ broadcasts each scale over tokens. With both paths of equal rank $r$, let $D=d_{\rm out}+d_{\rm in}$. The ideal packed storage per original weight is

$$
b=\frac{2\,[rD+16(D+r)]}{d_{\rm out}d_{\rm in}}.
$$

Each path stores $rD$ sign bits and $16(D+r)$ scale bits. For a single path, use half the numerator. Solve for $r$ and round to an allowed integer or kernel alignment, then recompute realized BPW. For example, $d_{\rm out}=4096$, $d_{\rm in}=11008$, and $r=133$ give $b\approx0.09992$ for two equal-rank paths, agreeing with Appendix D. Actual packed layouts can add padding.

## Protocol

```mermaid
flowchart TD
    W[Pretrained dense weight] --> P[Dual-SVID initializes primary path]
    W --> E[Original weight minus initial primary approximation]
    P --> E
    E --> R[Dual-SVID initializes residual path]
    P --> Q[Joint QAT with distillation from the FP16 teacher]
    R --> Q
    Q --> S[Pack the signs and store the FP16 scales]
    S --> A[Apply primary projection to input]
    S --> B[Apply residual projection to input]
    A --> Y[Sum the two outputs]
    B --> Y
```

---
# Questions

- How much of the quality gain over STBLLM remains under a matched training or distillation budget?
- At equal packed model size, which layers benefit most from a second branch and how should rank be allocated between branches?
- What is the actual peak memory and decode latency with both branches, latent KV caching, and the same attention implementation at different context lengths and batch sizes?
- Can the Table 14 throughput benchmark be reproduced with an explicit report of prompt length, packing and branch configuration, and prefill time?

---
# Related Topics

- [[002 - LittleBit-2 - Maximizing the Spectral Energy Gain in Sub-1-Bit LLMs via Latent Geometry Alignment]]
- Weight-only quantization, low-rank matrix approximation, and SVD
- Quantization-aware training, surrogate gradients, and knowledge distillation
- STBLLM, OneBit, BinaryMoS, and latent KV caching
