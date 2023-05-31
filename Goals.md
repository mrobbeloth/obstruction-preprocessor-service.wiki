# Main Questions to address
## Determine the best data sources to use for the obstructed image database
     1. COIL100 dataset is a collection of successive 5 degree shots for a total of 72 shots of an object, with 100 objects documented
        ("Real-time 100 object recognition system" IEEE conference on robotics and Automation 1996)
## Determine if artificial or realistic obstructions are better suited for study
## Determine the best data set to implement when training NNs (Neural Networks)
     1. Image pixel data per feature extraction segment from kmeans
     2. Centroid per feature extraction segment
     3. Chain codes from detatched edges
     4. Delaunay graphs & triangulation
          1. Angles connecting the centroids from the triangulation
     5. 3D Matrix of centroid graph for subsequent matching processor augmentations