# Overview of Obstruction Research SPUR '23

**Goal**: Identify obstructed images using neural network (NN) better than with the multi-pronged approach with [Obstruction](https://github.com/mrobbeloth/obstruction) Obstruction codebase.

## Services:
1. Pre-processing service/processor
2. Exemplar-processing processor
3. Matching-processor
4. Data-store service/processor
5. Visualization processor

## Datastore:
HDF5 w/ C++ bindings from full images to pre-processed images to characterization data from images

## Visualization Options:
1. Sci-plot
2. Matplotlib
3. Plplot (from obstruction research)

## Document generation:
1. Doxygen for code
2. Apache POI for documents, spreadsheets, etc. 
3. LibHaru for PDFs

## Image Processing and NN (Java used Weka):
1. Start with OpenCV w/ intrinsic and GPU support
2. Move down to CUDA low-level code if needed

## Development/Production Reproducibility:
Docker

## Development Environment:
1. [Visual Studio Code](https://code.visualstudio.com/docs/?dv=linux64_deb) w/ Extensions:
   1. C/C++ from Microsoft v1.15.4
   2. C/C++ Extension Pack from Microsoft v1.3.0
   3. Nsight Visual Studio Code Edition from NVIDIA v2023.2.32887604
2. Ubuntu 22.04 LTS
3. [PlantUML](https://plantuml.com/download) and Java for design support
4. [OpenCV](https://gist.github.com/raulqf/f42c718a658cddc16f9df07ecc627be7) with CUDA support
     1. For more help, check these links: [Official Nvidia CUDA Installation Guide](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html), [User Reviewed Installation Guide](https://www.cloudbooklet.com/how-to-set-up-deep-learning-architecture-on-ubuntu-22-04/), [Data Science Guide](https://towardsdatascience.com/opencv-cuda-aws-ec2-no-more-tears-60af2b751c46)