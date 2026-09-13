<h1 align="center">
  Survey of Different Techniques for Facial Reconstruction and Recognition
</h1>

<hr>

## Abstract

We experimentally compare classical and deep learning approaches to face recognition using a dataset of 400 frontal face images across 200 individuals and a subset of the CelebA dataset. We begin by implementing the Eigenfaces method of Turk and Pentland (1991), which applies Principal Component Analysis (PCA) to face images to construct a low-dimensional linear face space. Facial recognition is done by projecting new testing images onto the face space and comparing their coordinate values and Euclidean distances. We also investigate the reconstruction of human, non-human, and rotated images as we vary the number of principal components. We find that approximately 100 principal components provide sufficient reconstruction quality, beyond which further components yield diminishing returns that do not justify the added computational cost. We then compare this to a Convolutional Autoencoder, which performs an analogous compression-reconstruction pipeline but through non-linear transformations, allowing it to capture non-linear structure in face space that PCA's flat linear subspace cannot represent. Notably, a linear autoencoder with no activations and MSE loss is mathematically equivalent to PCA, making PCA a special case of the broader autoencoder framework. We investigate how hyperparameter choices in the autoencoder affect reconstruction quality, and how performance compares to the Eigenfaces and Fisherfaces method across varying conditions such as expression changes and unseen individuals. Our results suggest that while PCA-based Eigenfaces are computationally efficient and interpretable, the Convolutional Autoencoder achieves notably lower reconstruction error, particularly under expression variation.

## Notebooks

1. webcam_reconstruction.ipynb

    - Resulting "product" of research
    - Prompts a user to take a webcam photo, saved for reconstruction
    - Trained on CelebA dataset opposed to the smaller and stricter, FEI dataset
    - Reconstructs any image, demonstrated on attached poster or in this notebook
    
3. pca_baseline.ipynb

    - First "tutorial" notebook we started with
    - Breakdown and implementation of Eigenfaces paper
   
4. eigenfaces_vs_autoencoder.ipynb

    - Includes same implementation of Eigenfaces method, but compares it against an autoencoder
    - Architecture:
      
   
5. eigenfaces_vs_fisherfaces_cae.ipynb

    - Includes Eigenfaces method and autoencoder method but now introduces Fisherfaces
    - Reveals how Fisherfaces is better at reconstruction than Eigenfaces 
  

