We sincerely thank Reviewer 5LnM for the thoughtful feedback. We address each point below. New figures are in the [supplementary material](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf).

**W1 (M1): Gap between two-layer theory and deep architectures.**

We appreciate this concern. A full theoretical treatment of multi-layer networks is mathematically challenging due to complex cross-layer dynamics. Feature learning theory (Allen-Zhu & Li 2023; Jelassi et al. 2022; Cao et al. 2022) deliberately uses simplified architectures to isolate **universal principles** — signal learning, noise memorization, and transfer quality — that extend to deeper networks, though in forms harder to characterize rigorously. Our real-data experiments on ResNet, VGG, ViT, and MobileNet (Section 7) confirm these principles hold across architectures. We have added a discussion in the revision.

**W2 (M3): Practical identification of signal-active weights.**

Theorem 4.5 defines signal-active weights as $\langle \mathbf{w}_{j,r}, \mathbf{u}+\mathbf{v}_1 \rangle > 0$, but the shared signal $\mathbf{u}$ is a **latent quantity** not directly observable. We tested an activation proxy on CIFAR-10/ResNet18 (Table 1 in [supplementary](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf)): with a moderately trained upstream model, top-$k$ high-activation filters outperform bottom-$k$ at small $k$, confirming a subset of filters carries more transferable features. However, with stronger upstream models, the advantage reverses — high-activation filters specialize to $\mathbf{v}_1$ (task-specific) rather than $\mathbf{u}$ (shared). This motivates multi-task selection strategies (e.g., Wang et al. 2022) to disentangle $\mathbf{u}$ from $\mathbf{v}_1$. Details in the revision.

**W3 (m1): Experimental scale.** Our experiments cover 4 architectures, 3 task types, and both positive/negative transfer. We are happy to add specific ablations.

**W4 (m4): High-level intuition.** We have added: (1) a schematic diagram showing positive vs negative transfer pathways (Figure 2 in [supplementary](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf)), (2) a $\Gamma$ phase transition plot (Figure 3 in [supplementary](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf)), and (3) intuitive explanations before each main theorem.

**W5 (m5): Fine-tuning literature.** Our setting (partial inheritance + full training) is a form of full fine-tuning. Linear probing (frozen inherited weights) corresponds to $\eta_{\mathrm{inherited}} = 0$, eliminating the upstream-downstream interaction term. New synthetic experiments (Figure 6 in [supplementary](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf)) confirm: Full FT > Linear Probing > From Scratch, with the gap growing as $\|\mathbf{u}\|_2$ increases — consistent with the theory's signal amplification mechanism operating only under full fine-tuning.

**Q-5L1: Which aspects extend to deep/attention architectures?**

**A:** All three mechanisms are per-layer/per-filter properties: (1) signal amplification operates at each layer independently; (2) norm growth affects any trainable architecture; (3) signal-active selection concerns individual filters, not network structure. Extending the full mathematical framework to multi-layer dynamics is important future work.

**Q-5L2: Estimating $\Gamma$ in deep networks?**

**A:** Direct computation of $\Gamma = \alpha^2 N_1 \|\mathbf{u}\|_2^4 / (\sigma_{p,1}^2 \sigma_{p,2}^2 d)$ requires knowing $\mathbf{u}$ and $\sigma_p$, which are latent in deep networks. Potential proxies include CKA (Centered Kernel Alignment) for shared signal strength, and layer-wise gradient norms for noise levels. This is a valuable future direction.

**Q-5L3: Norm growth and downstream performance?**

**A:** We conducted a direct norm-scaling experiment on ResNet18/CIFAR-10: artificially multiplying upstream conv weights by $s \in \{0.1, \ldots, 5.0\}$ before transfer. The result is a clear inverted-U (Figure 4 in [supplementary](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf)): optimal at $s{=}0.5$ (84.99%), with both $s{\leq}0.1$ (73.93%) and $s{\geq}2.0$ (80.91%) causing negative transfer. This qualitatively validates Proposition 4.4's prediction that excessive norms degrade transfer.
