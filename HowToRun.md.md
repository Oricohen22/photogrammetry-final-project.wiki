# How to Run

Follow these steps to process the dataset with COLMAP:

## 1️⃣ Prepare
- Clone this repository.
- Download and extract the dataset from [Dataset](Dataset.md).

## 2️⃣ Install COLMAP
- Install COLMAP on your machine: [COLMAP GitHub](https://github.com/colmap/colmap)

## 3️⃣ Run SfM (Structure-from-Motion)
```bash
colmap automatic_reconstructor \
  --workspace_path project \
  --image_path project/images
```
The reconstruction results will be saved in the `project` folder.

