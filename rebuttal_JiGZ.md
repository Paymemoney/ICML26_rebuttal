We sincerely thank Reviewer JiGZ for the constructive feedback. We address each point below. New experimental figures are provided in the [supplementary material](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf).

**W1 (M1): Two-layer theory vs deep architectures.**

Fully analyzing multi-layer networks remains mathematically challenging, as cross-layer interactions create complex, often intractable dynamics. Feature learning theory (Allen-Zhu & Li 2023; Jelassi et al. 2022; Cao et al. 2022) deliberately uses simplified architectures to capture **common phenomena** in representation learning, rather than to reproduce every implementation detail. Despite their simplicity, such models have repeatedly shown that early learned features and noise can strongly influence downstream performance, even in deep networks. This explains why shallow analyses remain informative: they isolate core principles of signal learning, noise memorization, and transfer quality that extend to more complex architectures, though in forms harder to characterize with full mathematical rigor. Our real-data experiments on ResNet, VGG, ViT, and MobileNet (Section 7) confirm these mechanisms manifest consistently across architectures. We have added a discussion to the revision.

**W2 (m1): Limited experimental scale.**

As a theory-focused paper, our experiments already cover 4 architectures (ResNet/VGG/ViT/MobileNet), 3 task types (classification/segmentation/NLP), and both positive and negative transfer. We are happy to add specific ablations upon request.

**W3 (m2): Typos.** We will fix all identified errors in the revision: "two questions" → "three questions" (l.55), Theorem 4.3 cross-reference, Figure 2 colorbar annotation, and l.100 missing word.

**Q-J1: Can the mechanisms extend to deeper architectures?**

**A:** All three mechanisms — signal amplification, norm growth causing negative transfer, and signal-active weight selection — are structural insights that operate at the per-layer or per-filter level, independent of total network depth. When the upstream task has high-quality data with strong signal, deeper models are expected to preserve and propagate this useful structure across layers. Our real-data results (Section 7) support this conclusion. See our response to W1 above.

**Q-J2: How to identify signal-active weights in practice?**

**A:** Theorem 4.5 defines signal-active weights as those satisfying $\langle \mathbf{w}_{j,r}, \mathbf{u}+\mathbf{v}_1 \rangle > 0$, where $\mathbf{u}$ is the shared universal signal. A key challenge is that $\mathbf{u}$ is a **latent quantity** not directly observable. We investigated an activation proxy — ranking upstream filters by mean activation on downstream data — and conducted selective transfer experiments on CIFAR-10/ResNet18 (see Table 1 in [supplementary](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf)). With a moderately trained upstream model, top-$k$ high-activation filters outperform bottom-$k$ and random-$k$ at small $k$, confirming that a subset of filters carries more transferable features.

**Q-J3: Robustness to non-ideal signal/noise structure?**

**A:** Two perspectives:

*Real-data perspective:* Our signal/noise decomposition is a mathematical abstraction of the structure present in real data. For instance, in bird classification, discriminative features (eyes, beak, feathers) correspond to the signal, while background clutter corresponds to noise. Real features naturally have varying degrees of correlation and non-Gaussianity. Our idealized model captures the **core mechanism** — how shared structure transfers across tasks — rather than reproducing every statistical detail.

*Synthetic validation:* We also tested under t-distribution (df=5) and AR(1) correlated noise ($\rho=0.3$) on synthetic data (Figure 7 in [supplementary](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf)). The monotonic scaling behavior — transfer benefit increasing with $N_1$ and $\|\mathbf{u}\|_2$ — is preserved across all noise models. Non-Gaussian/correlated noise changes constant factors but not the leading-order scaling, consistent with the proof's reliance on sub-Gaussian concentration and high-dimensional orthogonality.

**Q-J4: Intuitive explanation for negative transfer threshold?**

**A:** The key quantity is $\Gamma = \alpha^2 N_1 \|\mathbf{u}\|_2^4 / (\sigma_{p,1}^2 \sigma_{p,2}^2 d)$. Intuitively: transfer succeeds when the upstream model has learned a **strong enough** shared signal ($\|\mathbf{u}\|$ large), with **sufficient data** ($N_1$ large) and **low noise** ($\sigma_{p,1}$ small). When $\Gamma$ is large, inherited weights amplify the shared signal; when $\Gamma$ is small, the inherited weights mostly carry noise that harms the downstream task. We have added a schematic diagram (Figure 2 in [supplementary](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf)) and a $\Gamma$ phase transition plot (Figure 3 in [supplementary](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf)) to make this intuition clear.
