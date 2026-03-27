We sincerely thank Reviewer 6TSm for the thoughtful feedback. We address each point below. New figures are in the [supplementary material](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf).

**W1 (M1): Two-layer theory vs deep architectures.**

We appreciate this concern. Fully analyzing multi-layer networks is mathematically challenging due to cross-layer interactions. Feature learning theory (Allen-Zhu & Li 2023; Jelassi et al. 2022; Cao et al. 2022) deliberately uses simplified models to capture universal phenomena — signal learning, noise memorization, and transfer quality — rather than to reproduce every practical detail. Despite their simplicity, such models have repeatedly shown that these principles strongly influence downstream performance even in deep networks. Our real-data experiments on ResNet, VGG, ViT, and MobileNet (Section 7) confirm the mechanisms hold across architectures. We have added a discussion in the revision.

**W2 (M3): Practical identification of signal-active weights.**

Theorem 4.5 defines signal-active weights via $\langle \mathbf{w}_{j,r}, \mathbf{u}+\mathbf{v}_1 \rangle > 0$, but the shared signal $\mathbf{u}$ is a **latent quantity** not directly observable. We tested an activation proxy with selective transfer on CIFAR-10/ResNet18 (Table 1 in [supplementary](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf)). With a moderately trained upstream model, top-$k$ high-activation filters outperform bottom-$k$ at small $k$. However, with stronger upstream models, the relationship reverses — high-activation filters specialize to $\mathbf{v}_1$ (task-specific) rather than $\mathbf{u}$ (shared). This highlights the challenge of disentangling $\mathbf{u}$ from $\mathbf{v}_1$ with single-task data, and motivates multi-task approaches like Wang et al. (2022).

**W3 (m3): Noise model assumptions.**

Two perspectives: (1) *Real-data:* Our signal/noise decomposition abstracts the structure in real data — e.g., discriminative features (signal) vs background clutter (noise) in image classification. Real features have varying correlation and non-Gaussianity; our model captures the core transfer mechanism rather than every statistical detail. (2) *Synthetic validation:* We tested under t-distribution (df=5) and AR(1) correlated noise ($\rho=0.3$) (Figure 7 in [supplementary](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf)). The monotonic scaling behavior — transfer benefit increasing with $N_1$ and $\|\mathbf{u}\|_2$ — is preserved. Non-Gaussian/correlated noise changes constant factors but not the leading-order scaling. We have added this discussion.

**W4 (m6): Cross-modal transfer.**

Our theory's core condition is shared signal structure ($\mathbf{u}$) between tasks, independent of data modality. Cross-modal transfer (e.g., audio→text) applies when underlying representation spaces share structure. Formally extending to cross-modal settings requires additional representation alignment assumptions, which we identify as valuable future work.

**Q-6T1: Evidence for extension to residual/Transformer architectures?**

**A:** Our real-data experiments (Section 7) include both ResNet (with residual connections) and ViT/DeiT (Transformer). The theoretical predictions — positive transfer with sufficient shared signal, negative transfer under mismatched tasks — hold consistently across all architectures. Additionally, a new norm-scaling experiment on ResNet18 (Figure 4 in [supplementary](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf)) shows a clear inverted-U between weight norm and downstream accuracy, qualitatively validating Proposition 4.4 in deep networks.

**Q-6T2: Cross-modal transfer applicability?**

**A:** See W4 above. The theory applies whenever shared signal structure exists, regardless of modality. Formal cross-modal extension requires additional alignment assumptions.

**Q-6T3: Correlated/non-Gaussian noise?**

**A:** See W3 above. Experiments confirm scaling behavior is robust to noise model choice (Figure 7 in [supplementary](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf)).
