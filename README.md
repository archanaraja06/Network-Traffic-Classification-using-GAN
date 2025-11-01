Implemented a Generative Adversarial Network (GAN) for VPN vs Non-VPN traffic classification using the ICSX VPN NON_VPN dataset.
The GAN generates synthetic feature samples to augment the training data and improve model performance.
Workflow includes data cleaning, feature scaling, graph creation using NetworkX, GAN training, synthetic data generation, and PCA visualization to compare real vs generated samples.
A Random Forest classifier was trained on the augmented dataset for final classification.
Achieved an accuracy of approximately 91.8% in distinguishing VPN and Non-VPN traffic.
Demonstrates that using GAN-generated synthetic data can enhance classifier robustness and detection accuracy in network traffic analysis.
