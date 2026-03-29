We sincerely thank you for the constructive feedback, especially the suggestion on bound tightness which we found particularly valuable. New figures and tables are in the [supplementary material](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf).

**W1: Tightness and empirical validation of the theoretical bounds.**

Following prior phase-transition validations in benign overfitting analyses, including [1,2,3], we validate our bounds through **phase transition analysis** rather than direct bound plotting. The constants $C_1, C_2, C_3$ in Theorems 4.2/4.3 are existential — their exact values are unknown, making it impractical to plot $\exp(-C_2 \cdot E)$ directly. Instead, we sweep a 2D grid of dimension $d$ and signal strength $\|\mathbf{u}\|_2$ (over 2,000 experiments), and compare the empirical phase transition boundary against the theoretical prediction.

**Key result (Figure 1 in [supplementary](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf)):** The theoretical boundaries (Theorems 4.2/4.3) correctly separate near-optimal regions (green) from high-error regions (red). The boundary *shape* is entirely from theory; only a single scalar constant is fitted to locate it. The cutoff heatmap (Figure 1 right panel) reveals where transfer makes the difference: the region between the two boundaries (blue) is where only transfer succeeds. This confirms the bounds capture the correct parameter dependencies ($N_1$, $\sigma_{p,1}$, $\|\mathbf{u}\|_2$, $\alpha$, $d$) and phase transition structure. In this sense, our bounds are tight: the theory determines the phase-boundary shape and scaling law, while only one scalar constant is fitted for location.

[1] Kou et al. Benign Overfitting in Two-Layer ReLU CNNs. ICML 2023.

[2] Cao, Chen, Belkin, and Gu. Benign Overfitting in Two-Layer Convolutional Neural Networks. NeurIPS 2022.

[3] Meng, Zou, and Cao. Benign Overfitting in Two-Layer ReLU Convolutional Neural Networks for XOR Data. ICML 2024.

**W2: Experimental setup details for ResNet transfer.**

In CIFAR, source/target classes are contiguous ranges re-indexed from 0. In ResNet, we replace only conv1 by a $3{\times}3$ stride-1 layer; the default maxpool and later stage downsampling are unchanged. In the actual transfer path, we keep the downstream architecture fixed and copy only the last \texttt{transfer\_conv} conv.weight tensors whose names exist in both models and whose shapes match exactly. If width/path does not match, the layer is skipped and left at random initialization (\texttt{strict=False}); no resizing/projection is used. Pretraining uses SGD (lr 0.01, momentum 0.9, weight decay $5\times 10^{-4}$), downstream fine-tuning uses SGD with 5-epoch warmup plus cosine decay, and batch size is 1024 in ResNet/VGG scripts.

**W3: Typos and presentation issues.** We will revise these presentation issues: "two questions" → "three" (l.55), make the truncated color scale explicit in Figure 2's colorbar, and fix the sentence around l.100 for clarity.

**W4: Relation to fine-tuning literature, especially linear probing vs full fine-tuning.** Linear probing corresponds to $\eta_{\mathrm{inherited}} = 0$ in our framework, removing the signal amplification term. New synthetic experiments (Figure 6 in [supplementary](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf)) confirm Full FT > LP > Scratch, with the gap growing with signal strength — validating that signal amplification only operates under full fine-tuning.

**Q-g1: Can you plot the theoretical upper bound?**

**A:** Directly plotting $\exp(-C_2 \cdot E)$ is impractical because $C_2$ is an unknown existential constant. Instead, we validate the bounds' structural predictions via phase transition heatmaps (Figure 1 in [supplementary](https://anonymous.4open.science/r/ICML26_rebuttal-8AD4/REBUTTAL_SUPPLEMENTARY.pdf)), following prior two-layer CNN benign-overfitting analyses [1,2,3]. See our response to W1.

**Q-g2: Details on the experimental setup (e.g., ResNet downsampling and optimizer)?**

**A:** Concretely, ResNet uses a $3{\times}3$ stride-1 conv1 for 32${\times}$32 inputs, while the default maxpool and later stage downsampling are unchanged. Transfer is partial and shape-matched: we copy only the last convolutional weight tensors whose names and shapes match between upstream and downstream; mismatched-width layers are skipped and keep downstream initialization. Training uses SGD (lr 0.01, momentum 0.9, weight decay $5\times 10^{-4}$) with 5-epoch warmup plus cosine decay downstream, and batch size 1024 in ResNet/VGG scripts.
