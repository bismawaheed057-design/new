```mermaid
flowchart TD

A[Dataset Selection - BIWI Head Pose Dataset] --> B[Keypoint Extraction - MediaPipe FaceMesh + Pose]
B --> C[Feature Preprocessing - Normalize by Nose Center - Scale by Inter-ocular Distance]
C --> D[Feature Vector Creation - Flatten Landmarks → .npz]
D --> E[Train–Test Split - Group Shuffle Split by Subject, 80/20]
E --> F[Model Architecture - MLP: 1024→512→256→128→3 - ReLU Activation]
F --> G[Training Setup - Adam Optimizer, LR=1e-4, MAE Loss, Early Stopping]
G --> H[Evaluation Metrics - MAE, MSE, RMSE, R²]
H --> I[Model Saving - Best Model → cervical_best.pth]
I --> J[Final Results - Test MAE ≈ 1.516°, R² = 0.99]

style A fill:#f4cccc,stroke:#c00000,stroke-width:2px,color:#000
style B fill:#ffe599,stroke:#b45f06,stroke-width:2px,color:#000
style C fill:#fff2cc,stroke:#bf9000,stroke-width:2px,color:#000
style D fill:#d9ead3,stroke:#38761d,stroke-width:2px,color:#000
style E fill:#c9daf8,stroke:#1155cc,stroke-width:2px,color:#000
style F fill:#cfe2f3,stroke:#073763,stroke-width:2px,color:#000
style G fill:#d0e0e3,stroke:#134f5c,stroke-width:2px,color:#000
style H fill:#ead1dc,stroke:#741b47,stroke-width:2px,color:#000
style I fill:#f9cb9c,stroke:#783f04,stroke-width:2px,color:#000
style J fill:#b6d7a8,stroke:#274e13,stroke-width:2px,color:#000


