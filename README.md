Assignment: Decision Tree - Structure vs. Texture Decomposition
Name: Richard Beaubouef
Date: 12/17/2025
Course: CS379 - Machine Learning

1. Description
This project implements a Decision Tree Classifier from scratch to solve an advanced image processing problem: Structure-Texture Decomposition.

Based on the research paper Structure-Texture Image Decomposition - Modeling, Algorithms, and Parameter Selection, an image 
 can be decomposed into:

 (Structure): The geometrical information, containing large objects and sharp edges.
 (Texture): The oscillating patterns, fine-scale details, and noise.
Instead of using the variational calculus or PDE-based methods (
 or 
) discussed in the text, this project trains a Decision Tree to classify individual pixels as "Structure" or "Texture" based on local feature statistics.

2. Splitting Approach Selection
I selected Information Gain (Entropy) as the splitting algorithm.

Reasoning: The goal is to classify pixels into discrete categories (Class 0: Structure, Class 1: Texture). Entropy measures the impurity of a dataset; a region of the image with mixed features (an edge boundary) has high entropy. The tree minimizes this entropy to create homogeneous leaves, effectively segmenting the image.
Comparison: Unlike "Variance Reduction" (used for regression/continuous values), Information Gain is the standard for categorical classification in algorithms like ID3 and C4.5.
3. Test Data Identification
To support the application, I generated a Synthetic Image that mimics the 
 model:

Structure (
): Created using flat intensity regions and a sharp step-edge (simulating the "geometrical information" and "edges" preserved by Total Variation models).
Texture (
): Created using high-frequency Gaussian noise (simulating the "oscillating nature" of texture described in the paper).
