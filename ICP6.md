## LDA


**Topic modeling** is a type of statistical modeling for discovering the abstract “topics” that occur in a collection of documents. 

**Latent Dirichlet Allocation (LDA)** is an example of topic model and is used to classify text in a document to a particular topic. It builds a topic per document model and words per topic model, modeled as Dirichlet distributions.


# **Hyperparameters:** 

These are adjustable parameters that must be tuned in order to obtain a model with optimal performance.

# Coherence Scores:

Coherence measures the relative distance between words within a topic. There are two major types C_V typically 0 < x < 1 and uMass -14 < x < 14. It's rare to see a coherence of 1 or +.9 unless the words being measured are either identical words or bigrams. Like United and States would likely return a coherence score of ~.94 or hero and hero would return a coherence of 1. The overall coherence score of a topic is the average of the distances between words. I try and attain a .7 in my LDAs if I'm using c_v I think that is a strong topic correlation.


# Screenshot of the GitHub repository

![](https://user-images.githubusercontent.com/77810354/109590409-f0e3b180-7b31-11eb-921c-19c1b387444a.PNG)

