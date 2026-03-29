We sincerely thank you for the constructive feedback. We address each point below. New figures and tables are in the [supplementary material](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf).

**W1: Extension of the two-layer theory and negative-transfer mechanism to deeper CNN/Transformer architectures.**

A full deep-network theory remains challenging because of cross-layer interactions. Following standard feature-learning practice, we use a two-layer model to isolate signal amplification, noise memorization, and transfer quality, and then test whether these mechanisms appear in deep models. Our ResNet, VGG, ViT, and MobileNet results in Section 7 show consistent qualitative behavior. Our proofs therefore remain specific to the two-layer setting, while the deep-architecture claim is empirical and mechanistic rather than a formal extension.

**W2: Limited experimental scale and the need for stronger empirical validation.**

As a theory-focused paper, our experiments already cover 4 architectures, 3 task types, and both positive and negative transfer. We are happy to add specific ablations upon request.

**W3: Practical identification of signal-active weights.**

We agree that providing a concrete identification method is important for bridging theory and practice. We have developed an activation-based proxy and validated it with selective transfer experiments — please see our detailed response in Q-J2 below.

**W4: Typos and presentation issues.** We acknowledge the following errors: "two questions" → "three questions" (l.55), Theorem 4.3 should cite "Condition 4.1" (not "Condition 3.1"), Figure 2 colorbar annotation, and l.100 missing word.

**Q-J1: Can the mechanisms extend to deeper architectures?**

**A:** The three mechanisms are local rather than architecture-specific: signal amplification acts layerwise, norm growth can degrade transfer in any trainable network, and signal-active selection is defined at the filter/feature level. We therefore expect them to persist in deep models, although a full proof for multi-layer dynamics is future work. Empirically, our NLP transfer results in Table 2 show negative transfer between weakly related tasks, supporting Proposition 4.4 beyond the two-layer model.

**Q-J2: How to identify signal-active weights in practice?**

**A:** Theorem 4.5 characterizes signal-active weights by alignment with the latent shared signal, which is not directly observable. As a practical proxy, we rank filters by mean activation on downstream data and test selective transfer on CIFAR-10/ResNet18. In supplementary Table 1, top-$k$ high-activation filters outperform bottom-$k$ and random-$k$ at small $k$, suggesting that a subset of filters carries the transferable shared signal.

**Q-J3: Robustness to non-ideal signal/noise structure?**

**A:** Our signal/noise decomposition is an abstraction, not a literal claim that real data are exactly Gaussian and orthogonal. To test robustness, we also used t-distributed noise (df=5) and AR(1) correlated noise ($\rho=0.3$); the main monotonic trends with $N_1$ and $\|\mathbf{u}\|_2$ remain the same (supplementary Figure 7). This suggests that non-Gaussianity and correlation mainly change constants, not the leading-order scaling.

**Q-J4: Intuitive explanation for negative transfer threshold?**

**A:** The threshold is controlled by $\Gamma = \alpha^2 N_1 \|\mathbf{u}\|_2^4 / (\sigma_{p,1}^2 \sigma_{p,2}^2 d)$. Intuitively, transfer helps when upstream training learns enough shared signal relative to noise: larger $\|\mathbf{u}\|$, larger $N_1$, and smaller $\sigma_{p,1}$ all increase $\Gamma$. Large $\Gamma$ means inherited weights amplify useful shared structure; small $\Gamma$ means they mainly carry noise and can hurt downstream learning. We added a schematic and phase-transition plot in supplementary Figures 2-3 to make this intuition explicit.
