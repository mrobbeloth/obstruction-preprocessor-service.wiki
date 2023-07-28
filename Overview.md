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
   3. C/C++ Themes from Microsoft v2.0.0
   4. Nsight Visual Studio Code Edition from NVIDIA v2023.2.32887604
   5. CMake twxs v0.0.17
   6. CMake Tools from Microsoft v1.14.33
   7. GitHub Pull Requests and Issues from GitHub v0.64.0
   8. Add this line to the project's include paths to connect opencv2: "/usr/local/include/opencv4/opencv2/**"
   9. Recommended compilers are [Cuda-GDB](https://docs.nvidia.com/nsight-visual-studio-code-edition/cuda-debugger/index.html) or NVCC. Both can be found in usr/local/cuda/bin after the instructions to install OpenCV with cuda support have been complete.
   10. [SuperString Library](https://www.boutglay.com/SuperString/)
   11. Boost library for legacy support with nvcc compiler (libboost-dev)
2. Ubuntu 22.04 LTS
3. [PlantUML](https://plantuml.com/download) and Java for design support
4. [OpenCV](https://towardsdatascience.com/opencv-cuda-aws-ec2-no-more-tears-60af2b751c46) with CUDA support 
     1. Be sure to change the opencv install lines to 4.2.0, not 4.5.2 from the link below
     2. For more help, check this gist which details our exact buildflow: [Gist](https://gist.github.com/mrobbeloth/04826688b37e157c6954f44d79d89f23)
5. Extraneous libraries to the project
     1. [Levenshteinn distance libraries](https://github.com/maxbachmann/rapidfuzz-cpp)
     2. [Excel Manipulation Libraries](https://github.com/troldal/OpenXLSX#build-instructions)
     3. [Parallel Hashmap Libraries](https://github.com/greg7mdp/parallel-hashmap)
     4. [PLPlot](https://sourceforge.net/p/plplot/wiki/Building_PLplot/)