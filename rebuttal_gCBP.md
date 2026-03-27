We sincerely thank Reviewer gCBP for the constructive feedback, especially the suggestion on bound tightness which we found particularly valuable. New figures are in the [supplementary material](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf).

**W1 (M2): Tightness of theoretical bounds.**

Following Kou et al. (ICML 2023, "Benign Overfitting in Two-Layer ReLU CNNs"), we validate our bounds through **phase transition analysis** rather than direct bound plotting. The constants $C_1, C_2, C_3$ in Theorems 4.2/4.3 are existential — their exact values are unknown, making it impractical to plot $\exp(-C_2 \cdot E)$ directly. Instead, we sweep a 2D grid of dimension $d$ and signal strength $\|\mathbf{u}\|_2$ (over 2,000 experiments), and compare the empirical phase transition boundary against the theoretical prediction.

**Key result (Figure 1 in [supplementary](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf)):** The theoretical boundaries (Theorems 4.2/4.3) correctly separate near-optimal regions (green) from high-error regions (red). The boundary *shape* is entirely from theory; only a single scalar constant is fitted to locate it. The cutoff heatmap (Figure 1 right panel) reveals where transfer makes the difference: the region between the two boundaries (blue) is where only transfer succeeds. This confirms the bounds capture the correct parameter dependencies ($N_1$, $\sigma_{p,1}$, $\|\mathbf{u}\|_2$, $\alpha$, $d$) and phase transition structure. The level of validation follows the established standard in feature learning theory (Kou et al. 2023; Cao et al. 2022).

**W2 (M1): Two-layer theory vs deep architectures.**

A full theoretical treatment of multi-layer networks remains challenging due to cross-layer interactions. Feature learning theory (Allen-Zhu & Li 2023; Jelassi et al. 2022) deliberately uses simplified models to isolate universal principles that extend to deeper architectures. Our real-data experiments (Section 7) on ResNet, VGG, ViT, and MobileNet confirm these principles hold across architectures. We have added a discussion in the revision.

**W3 (m2): Typos.** All fixed: "two questions" → "three" (l.55), Theorem 4.3 cross-reference, Figure 2 colorbar, l.100.

**W4 (m4): High-level intuition.** We have added a schematic diagram (Figure 2 in [supplementary](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf)) and a $\Gamma$ phase transition plot (Figure 3 in [supplementary](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf)), plus intuitive paragraphs before main theorems.

**W5 (m5): Fine-tuning literature.** Linear probing corresponds to $\eta_{\mathrm{inherited}} = 0$ in our framework, removing the signal amplification term. New synthetic experiments (Figure 6 in [supplementary](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf)) confirm Full FT > LP > Scratch, with the gap growing with signal strength — validating that signal amplification only operates under full fine-tuning.

**Q-g1: Can you plot the theoretical upper bound?**

**A:** Directly plotting $\exp(-C_2 \cdot E)$ is impractical because $C_2$ is an unknown existential constant. Instead, we validate the bounds' structural predictions via phase transition heatmaps (Figure 1 in [supplementary](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf)), following Kou et al. (2023). See our response to W1.

**Q-g2: More experimental details?**

**A:** We will add detailed experimental settings (downsampling strategy, optimizer, learning rate schedule, etc.) in the revision appendix.
