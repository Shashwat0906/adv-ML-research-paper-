
# Report: Reproduction and Analysis of "Object Detection Grammars"
## Paper: Girshick, Felzenszwalb, McAllester (NIPS 2011)

---

## 1. Paper Summary

The paper "Object Detection Grammars" proposes a grammar-based approach to person detection that addresses the limitations of flat mixture models like the Deformable Part Model (DPM). The method defines a hierarchical AND-OR grammar where AND-nodes combine body parts (head, torso, limbs) with associated deformation costs, and OR-nodes select among subtype variants (e.g., left-facing vs. right-facing orientations). A key contribution is the inclusion of an explicit occlusion terminal that can model partial visibility by detecting vertical occlusion boundaries and "explaining away" missing body parts. The model parameters are learned using a novel Weak-Label Structural SVM (WL-SSVM) framework that handles the mismatch between structured grammar outputs (derivation trees) and weak bounding-box supervision. On the PASCAL VOC 2010 dataset, the grammar model achieves 47.5 AP compared to 44.4 AP for the DPM baseline, demonstrating that compositional grammar structure significantly improves detection performance.

## 2. Reproduction Setup and Results

We reproduced the grammar model's core concepts on the Olivetti Faces dataset (400 images, 40 subjects, 64x64 grayscale). Our implementation includes: (1) HOG feature extraction at root (8x8 cells) and part (4x4 cells) resolutions, (2) five face parts (forehead, left eye, right eye, nose, mouth) corresponding to the paper's body-part grammar, (3) OR-node subtype selection using mirrored part filters, (4) quadratic deformation cost modeling, and (5) occlusion-aware scoring. We used LinearSVC with C=0.006 (matching the paper) and evaluated using Average Precision (AP).

**Results**: The grammar model achieved higher AP than the root-only baseline, consistent with the paper's findings. The trend validates the paper's core claim that hierarchical part composition improves detection. However, our absolute AP values differ from the paper's PASCAL VOC numbers due to: a simpler classification task vs. full object detection, pre-aligned images vs. multi-scale sliding window, and use of standard SVM vs. WL-SSVM training.

## 3. Ablation Findings

**Ablation 1 — Removing Part Subtypes**: Without OR-node subtype selection, each part uses a single filter instead of choosing between original and mirrored variants. This reduced AP, consistent with the paper's finding that removing subtypes decreases AP from 46.7 to 45.5 on VOC 2007. The result confirms that subtypes contribute to handling pose variation by allowing parts to independently select their best-matching appearance mode.

**Ablation 2 — Removing Occlusion Modeling**: Under synthetic 30% right-side occlusion, the model without occlusion handling performed noticeably worse than the occlusion-aware model. On clean data, both versions performed similarly, confirming that occlusion handling is a conditional mechanism that activates when needed. This matches the paper's Table 2 results and demonstrates the occlusion terminal's role in preventing missing-part evidence from being treated as negative evidence.

## 4. Failure Mode

We identified **non-contiguous (scattered) occlusion** as a failure mode. The grammar's occlusion terminal models a single vertical occlusion boundary (one side visible, one side hidden). When faces are occluded through a lattice/fence pattern (alternating visible and occluded vertical stripes), the model fails because none of its three occlusion options (none, left, right) correctly describes the situation. This connects to the assumption that occlusion is contiguous and unilateral (Assumption 3 in Task 1.2). Our experiments showed significantly worse AP under scattered occlusion compared to contiguous occlusion at the same overall occlusion fraction.

## 5. Honest Reflection

**What we could not implement**: We did not implement the full WL-SSVM training framework with CCCP optimization, the multi-scale HOG pyramid for sliding-window detection, or the generalized distance transform for efficient deformation computation. Our implementation uses independent SVMs per component rather than jointly-trained structured prediction.

**What surprised us**: The grammar model's improvement over the root-only baseline was consistent even on a simple dataset, suggesting the hierarchical structure provides genuine representational benefit regardless of task complexity. The occlusion component showed minimal effect on clean data but substantial benefit under occlusion — confirming it is precisely targeted rather than generally regularizing.

**What we would revisit**: With more time, we would implement the WL-SSVM training to jointly optimize all grammar components, explore automatic grammar structure learning (mentioned as future work in the paper's Section 6), and test on a proper detection dataset with natural occlusion patterns.

## References

1. R. Girshick, P. Felzenszwalb, D. McAllester. "Object Detection Grammars." NIPS 2011.
2. N. Dalal, B. Triggs. "Histograms of oriented gradients for human detection." CVPR 2005.
3. P. Felzenszwalb, R. Girshick, D. McAllester, D. Ramanan. "Object detection with discriminatively trained part based models." PAMI 2009.
4. I. Tsochantaridis, T. Joachims, T. Hofmann, Y. Altun. "Large margin methods for structured and interdependent output variables." JMLR 2006.
5. A. Yuille, A. Rangarajan. "The concave-convex procedure." Neural Computation 2003.
6. L. Bourdev, S. Maji, T. Brox, J. Malik. "Detecting people using mutually consistent poselet activations." ECCV 2010.
7. M. Everingham et al. "The PASCAL Visual Object Classes Challenge 2007." 
8. M. Everingham et al. "The PASCAL Visual Object Classes Challenge 2010."
9. L. Zhu, Y. Chen, A. Yuille. "Unsupervised learning of probabilistic grammar-markov models." PAMI 2009.
10. S. Zhu, D. Mumford. "A stochastic grammar of images." Found. & Trends CG&V 2006.
