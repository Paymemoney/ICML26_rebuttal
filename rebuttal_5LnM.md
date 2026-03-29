We sincerely thank you for the thoughtful feedback. We address each point below. New figures and tables are in the [supplementary material](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf).

**W1: Gap between the two-layer analysis and deep/attention architectures.**

We appreciate this concern. A full theoretical treatment of multi-layer networks is mathematically challenging due to complex cross-layer dynamics. Feature learning theory (Allen-Zhu & Li 2023; Jelassi et al. 2022; Cao et al. 2022) deliberately uses simplified architectures to isolate **universal principles** — signal learning, noise memorization, and transfer quality — that extend to deeper networks, though in forms harder to characterize rigorously. Our real-data experiments on ResNet, VGG, ViT, and MobileNet (Section 7) confirm these principles hold across architectures. To be precise, our formal proofs remain specific to the two-layer setting, while the extension to deep architectures is a qualitative claim supported by the experiments in Section 7.

**W2: Relation to fine-tuning literature, especially linear probing vs full fine-tuning.**

**A2:** We agree that the comparison between linear probing and full fine-tuning is highly relevant here. In our framework, partial inheritance with downstream adaptation is a form of full fine-tuning, whereas linear probing corresponds to freezing the inherited weights, i.e., $\eta_{\mathrm{inherited}} = 0$, which removes the upstream-downstream interaction term. To make this connection explicit, we added new synthetic experiments (Figure 6 in [supplementary](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf)) showing that Full FT > Linear Probing > From Scratch, with the gap growing as $\|\mathbf{u}\|_2$ increases. This is consistent with our theory: signal amplification operates only when the inherited weights continue to adapt during downstream training. If there is a specific paper you have in mind, we would be happy to include it in the related-work discussion in the revision.

**W3: Relation to gradient-based strategies.**

We agree that gradient-based selection methods are highly relevant. Under the same stage-1 setup as our signal-active experiment, we rank conv filters by gradient or activation magnitude and transfer the top-$k$\% filters. Gradient-based selection beats random at $k{=}10\%$ (86.6 vs. 85.0 $\pm$ 0.43) and $k{=}30\%$ (87.0 vs. 86.0 $\pm$ 1.02), while activation-based selection is also competitive (86.4 and 87.4). This is not a full reproduction of Wang et al.'s layer-wise setting, but it provides a practical bridge between our signal-active analysis and gradient-based transfer strategies.

**W4: Need for higher-level intuition and schematic explanation.** We now provide a schematic transfer diagram (Figure 2 in [supplementary](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf)), a $\Gamma$ phase-transition plot (Figure 3 in [supplementary](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf)), and intuitive explanations before the main theorems.

**Q-5L1: Which aspects extend to deep/attention architectures?**

**A:** What we expect to extend is the qualitative mechanism, not the exact two-layer formula. In deep/attention architectures, signal amplification should still occur when inherited features aligned with shared structure are further refined downstream; norm growth should still hurt transfer when pretrained weights become too dominant; and only a subset of inherited features should be truly transfer-useful. What remains shallow-specific is the formal analysis: the exact $\Gamma$ threshold, the closed-form error decomposition, and the single-layer alignment condition used in our proofs. So for deep/attention models, our claim is mechanism-level and experimentally supported (ResNet/VGG/ViT/MobileNet), rather than a formal theorem beyond the two-layer setting.

**Q-5L2: Estimating $\Gamma$ in deep networks?**

**A:** Direct computation of $\Gamma = \alpha^2 N_1 \|\mathbf{u}\|_2^4 / (\sigma_{p,1}^2 \sigma_{p,2}^2 d)$ requires knowing $\mathbf{u}$ and $\sigma_p$, which are latent in deep networks. Potential proxies include CKA (Centered Kernel Alignment) for shared signal strength, and layer-wise gradient norms for noise levels. This is a valuable future direction.

**Q-5L3: Norm growth and downstream performance?**

**A:** We conducted a direct norm-scaling experiment on ResNet18/CIFAR-10: artificially multiplying upstream conv weights by $s \in \{0.1, \ldots, 5.0\}$ before transfer. The result is a clear inverted-U (Figure 4 in [supplementary](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf)): optimal at $s{=}0.5$ (84.99%), with both $s{\leq}0.1$ (73.93%) and $s{\geq}2.0$ (80.91%) causing negative transfer. This qualitatively validates Proposition 4.4's prediction that excessive norms degrade transfer.
