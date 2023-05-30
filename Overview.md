# Overview of Obstruction Research SPUR '23

**Goal**: Identify obstructed images using neural network (NN) better than with the multi-pronged approach with Obstruction[https://github.com/mrobbeloth/obstruction] codebase.

Services:
1. Pre-processing service/processor
2. Exemplar-processing processor
3. Matching-processor
4. Data-store service/processor
5. Visualization processor

Datastore:
HDF5 w/ C++ bindings from full images to pre-processed images to characterization data from images

Visualization Options:
1. Sci-plot
2. Matplotlib
3. Plplot (from obstruction research)

Document generation:
1. Doxygen for code
2. Apache POI for documents, spreadsheets, etc. 
3. LibHaru for PDFs

Image Processing and NN (Java used Weka):
1. Start with OpenCV w/ intrinsics and GPU support
2. Move down to CUDA low-level code if needed

Development/Production Reproducibility:
Docker

Development Environment:
1. Visual Studio Code
2. Ubuntu 22.04 LTS