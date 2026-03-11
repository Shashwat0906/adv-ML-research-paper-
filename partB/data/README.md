# Dataset Information

## Dataset: Olivetti Faces (AT&T Faces)

### Source
- Loaded via `sklearn.datasets.fetch_olivetti_faces()`
- Originally collected by AT&T Laboratories Cambridge between 1992 and 1994

### Description
- **400 images** of **40 distinct subjects** (10 images per subject)
- Each image is **64×64 pixels**, grayscale
- Images contain variation in lighting, facial expressions, and accessories (glasses)

### Usage in Notebooks
- **Task 2.1**: Dataset is loaded and preprocessed (HOG feature extraction)
- **Task 2.2**: Used to train and evaluate the grammar-inspired hierarchical part-based model
- **Task 2.3**: Results comparison and evaluation using Average Precision (AP)
- **Task 3.1**: Same dataset used for ablation experiments
- **Task 3.2**: Modified versions of the dataset created to demonstrate failure modes

### Why This Dataset
The Olivetti Faces dataset is analogous to the person detection task in the paper:
- Faces have natural hierarchical part structure (eyes, nose, mouth) similar to the body-part grammar
- Variation in pose/expression mirrors the subtype OR-nodes in the grammar model
- Small size allows efficient experimentation without GPU resources

### Preprocessing
1. Images loaded as 64×64 grayscale arrays
2. HOG features extracted using `skimage.feature.hog` with parameters matching the paper's approach
3. For part-based models, images are divided into spatial sub-regions for part filter extraction
