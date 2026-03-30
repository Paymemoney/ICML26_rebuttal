We sincerely thank you for the thoughtful feedback. We address each point below. New figures and tables are in the [supplementary material](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf).

**W1: Limited formal extension from the two-layer theory to deep architectures.**

Our formal proofs remain specific to the two-layer setting. What we expect to extend is the qualitative mechanism: signal amplification through inherited weights, norm growth as a source of negative transfer, and the fact that only a subset of inherited filters are transfer-useful. These mechanisms are supported empirically in Section 7 across ResNet, VGG, ViT, and MobileNet, but we do not claim a formal theorem for residual or Transformer dynamics.

**W2: Idealized Gaussian/orthogonal noise assumptions.**

We agree this assumption is stylized. To test robustness, we added synthetic experiments with non-Gaussian and correlated noise (t-distribution and AR(1) noise; Figure 7 in [supplementary](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf)). The same monotonic trends with $N_1$ and $\|\mathbf{u}\|_2$ persist, suggesting that the qualitative phase transition is robust, while exact constants depend on the noise model.

**W3: Limited practical guidance for identifying signal-active weights.**

We now make this bridge more explicit. A practical approximation is to compute filter-wise scores on downstream data, rank filters, and transfer only the top-$k$. In the CIFAR-10/ResNet18 stage-1 setting, Table 1 in [supplementary](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf) shows that top-activation filters outperform bottom-$k$ and random-$k$ at small $k$, while Table 4 shows that top-$k$ filters selected by downstream gradient or activation magnitude outperform random selection at small-to-moderate $k$ (e.g., gradient 86.6 vs.\ random 85.0 $\pm$ 0.43 at $k{=}10\%$; activation 87.4 at $k{=}30\%$). This is not a full production algorithm, but it provides a concrete practical proxy for the theoretical notion of signal-active weights.

**Q-6T1: Evidence for extension to residual/Transformer architectures?**

**A:** Preliminary evidence comes from both Section 7 and new supplementary experiments. ResNet results cover residual connections; ViT/DeiT results cover Transformer-style architectures. We also added a norm-scaling experiment on ResNet18 (Figure 4 in [supplementary](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf)) showing an inverted-U relation between inherited weight norm and downstream accuracy, qualitatively matching Proposition 4.4. Our current claim is therefore qualitative extension plus empirical support, not a formal deep-network proof.

**Q-6T2: Cross-modal transfer applicability?**

**A:** We now added a preliminary aligned audio-to-text pilot (Table 5 in [supplementary](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf)): source = synthetic speech generated from AG News texts and embedded by a frozen Whisper-medium encoder; target = text embedded by frozen `bert-base-uncased`; transfer is implemented with a lightweight MLP with modality-specific linear adapters and a shared two-layer backbone; source and target train pools are disjoint. In the extreme low-shot regime (2 examples/class), transfer improves over scratch (78.75 $\pm$ 7.10 for full FT, 77.19 $\pm$ 5.38 for frozen transfer, vs.\ 71.25 $\pm$ 7.10 from scratch; 5 seeds). At 4 examples/class the gap largely vanishes. We therefore view cross-modal transfer as plausible when the modalities are strongly aligned by shared semantics, but still not as a general theorem-level extension.

**Q-6T3: Correlated/non-Gaussian noise?**

**A:** Yes. Figure 7 in [supplementary](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf) tests correlated and non-Gaussian noise and preserves the same qualitative scaling behavior. This suggests the conclusions about when transfer helps or hurts are robust beyond the Gaussian-orthogonal idealization, although the exact constants in the bounds are not expected to remain unchanged.
