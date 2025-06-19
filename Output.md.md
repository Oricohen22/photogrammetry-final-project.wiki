✅ Output
After running the SfM pipeline with COLMAP, the reconstruction results will be saved inside the project folder.

Below is an overview of the main folders and their contents:

📂 project/sparse
Contains the sparse reconstruction (camera poses and sparse point cloud).

Generated during the Structure-from-Motion step.

📂 project/dense
Contains the dense reconstruction results.

Includes depth maps, dense point clouds, and meshes if you run dense stereo.

📂 project/images
Stores the original images used for the reconstruction.

👀 How to view the results
You can open the sparse and dense models using the COLMAP GUI:

Open COLMAP.

Go to File → Open Project.

Select the project folder and browse the reconstruction.

📌 Tip
For further processing or visualization, you can also use third-party 3D viewers to open the generated point clouds or meshes.