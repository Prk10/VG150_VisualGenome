# VG150 Visual Genome

Welcome to the **VG150 Visual Genome** repository. This repo provides the essential annotation files and preprocessed data splits required to work with the **VG150** benchmark, the standard dataset for Scene Graph Generation (SGG) tasks (consisting of the most frequent 150 object categories and 50 relationship predicates).

## 📂 Repository Contents

This repository contains the metadata and annotation files necessary to train and evaluate SGG models (such as Neural Motifs, VCTree, or Unbiased SGG).

### 1. `VG-SGG-dicts-with-attri.json`
**Purpose: Label Dictionary**
This JSON file maps the numerical class indices found in the HDF5 file back to human-readable strings.
* **Structure:**
    * `idx_to_label`: Maps object integers (e.g., `1`) to names (e.g., `"cat"`).
    * `idx_to_predicate`: Maps relationship integers to names (e.g., `"on"`, `"eating"`).
    * `idx_to_attribute`: Maps attribute integers to names (e.g., `"black"`, `"wood"`).

### 2. `VG-SGG-with-attri.h5`
**Purpose: Preprocessed Annotations**
This HDF5 file contains the dense numerical arrays used for model training. It includes the ground truth data for objects, bounding boxes, and relationships.
* **Key Keys:**
    * `labels`: Vector of object class indices.
    * `boxes_1024` / `boxes_512`: Bounding boxes resized to specific scales.
    * `relationships`: Indices of relationship pairs (subject_idx, object_idx, predicate_id).
    * `split`: A mask indicating if an image belongs to the Train, Test, or Validation set.

### 3. `image_data.json`
**Purpose: Image Metadata**
Contains metadata regarding the original images from the Visual Genome dataset.
* **Key Keys:**
    * `image_id`: Unique identifier to match annotations to `.jpg` files.
    * `width` / `height`: Original dimensions of the image.
    * `url`: Source URL (useful for downloading missing images).

### 4. `scene_graphs.json`
**Purpose: Graph Structure**
This file contains the structured scene graph data (objects, attributes, and relationships) for the images. While the `.h5` file is flattened for training, this JSON is often used to inspect the raw hierarchical structure of the scene graphs.

---

## Getting Started

I have provided a Jupyter Notebook, **`Getting-Started.ipynb`**, to help you onboard quickly.

### What the Notebook does:
1.  **Data Loading:** Demonstrates the correct way to load the `.h5` dataset file using `h5py` and parse the JSON dictionaries.
2.  **Decoding Labels:** Shows how to translate the numerical outputs from the dataset back into readable text (e.g., converting `15` → `"table"`).
3.  **Visualization:** Guides you through loading an image and overlaying the ground truth bounding boxes and relationship labels. This is critical for verifying that your image paths are set up correctly.

### Prerequisites
The images can be obtained from this link: https://homes.cs.washington.edu/~ranjay/visualgenome/api.html
Download Part 1 and Part 2 from the link above.
To run the notebook and use these files, you will need the actual images (VG_100K) and the following Python libraries:

```bash
pip install numpy h5py matplotlib pillow
