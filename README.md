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
  
      ```
      Autoencoder Model Summary
      ----------------------------------------------------------------
              Layer (type)               Output Shape         Param #
      ================================================================
                  Conv2d-1         [-1, 16, 200, 180]             160
               LeakyReLU-2         [-1, 16, 200, 180]               0
               MaxPool2d-3          [-1, 16, 100, 90]               0
                  Conv2d-4          [-1, 32, 100, 90]           4,640
               LeakyReLU-5          [-1, 32, 100, 90]               0
               MaxPool2d-6           [-1, 32, 50, 45]               0
                  Conv2d-7           [-1, 64, 50, 45]          18,496
               LeakyReLU-8           [-1, 64, 50, 45]               0
               MaxPool2d-9           [-1, 64, 25, 22]               0
                 Linear-10                  [-1, 128]       4,505,728
                Encoder-11                  [-1, 128]               0
                 Linear-12                [-1, 35200]       4,540,800
        ConvTranspose2d-13           [-1, 32, 25, 22]          18,464
              LeakyReLU-14           [-1, 32, 25, 22]               0
               Upsample-15           [-1, 32, 50, 44]               0
        ConvTranspose2d-16           [-1, 16, 50, 44]           4,624
              LeakyReLU-17           [-1, 16, 50, 44]               0
               Upsample-18          [-1, 16, 100, 88]               0
        ConvTranspose2d-19           [-1, 1, 100, 88]             145
              LeakyReLU-20           [-1, 1, 100, 88]               0
               Upsample-21          [-1, 1, 200, 180]               0
                 Conv2d-22          [-1, 1, 200, 180]              10
                Sigmoid-23          [-1, 1, 200, 180]               0
                Decoder-24          [-1, 1, 200, 180]               0
      ================================================================
      Total params: 9,093,067
      Trainable params: 9,093,067
      Non-trainable params: 0
      ```
      
   
5. eigenfaces_vs_fisherfaces_cae.ipynb

    - Includes Eigenfaces method and autoencoder method but now introduces Fisherfaces
    - Reveals how Fisherfaces is better at recognition than Eigenfaces 
  

