# paper_deterioration_project
Deep learning for early detection of paper biodeterioration (insect &amp; mold) on digitized heritage. Benchmarks VGG-16, ResNet-50/101, and MobileNet V2 on 274 annotated images. MobileNet V2 achieves best balance of accuracy, F1, and efficiency for preventive conservation.
The paper_deterioration_project explores the use of deep learning for detecting early-stage biodeterioration—particularly insect damage and mold growth—on digitized paper-based cultural heritage materials. This research addresses the persistent challenge of preserving fragile collections, especially in tropical and resource-limited contexts where environmental and biological stressors accelerate deterioration.

A curated dataset of 274 conservation-grade images was annotated into two classes and evaluated using stratified three-fold cross-validation. Four ImageNet-pretrained convolutional neural networks (CNNs)—VGG-16, ResNet-50, ResNet-101, and MobileNet V2—were benchmarked. While all models achieved comparable mean accuracy (~0.72), MobileNet V2 demonstrated superior weighted F₁-score (0.681) and lower training latency, outperforming deeper architectures in both efficiency and minority-class detection.

Key contributions include:
A reproducible pipeline for training and benchmarking CNNs on small, domain-specific heritage datasets.
Demonstration of MobileNet V2’s lightweight architecture as effective for rapid detection and feasible for edge deployment, enabling real-time diagnostics in collection environments with limited computational resources.
Recommendations for expanding datasets, applying model explainability (Grad-CAM), and exploring transformer-based architectures for future work.
This project contributes a scalable, AI-driven framework for integrating machine learning into preventive conservation workflows, advancing the intersection of conservation science, digital heritage, and library technology.
