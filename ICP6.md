## LDA


**Topic modeling** is a type of statistical modeling for discovering the abstract “topics” that occur in a collection of documents. 

**Latent Dirichlet Allocation (LDA)** is an example of topic model and is used to classify text in a document to a particular topic. It builds a topic per document model and words per topic model, modeled as Dirichlet distributions.


# **Hyperparameters:** 

These are adjustable parameters that must be tuned in order to obtain a model with optimal performance.

# Coherence Scores:

Coherence measures the relative distance between words within a topic. There are two major types C_V typically 0 < x < 1 and uMass -14 < x < 14. It's rare to see a coherence of 1 or +.9 unless the words being measured are either identical words or bigrams. Like United and States would likely return a coherence score of ~.94 or hero and hero would return a coherence of 1. The overall coherence score of a topic is the average of the distances between words. I try and attain a .7 in my LDAs if I'm using c_v I think that is a strong topic correlation.


### # Screenshot of the GitHub repository

![](https://user-images.githubusercontent.com/77810354/109590409-f0e3b180-7b31-11eb-921c-19c1b387444a.PNG)

## Description:

pyLDAvis is a interactive LDA visualization python package. What my results look like? I took one screenshot of pyLDAvis result as shown in the below figure. The area of circle represents the importance of each topic over the entire corpus, the distance between the center of circles indicate the similarity between topics. For each topic, the histogram on the right side listed the top 30 most relevant terms. LDA helped me extracted 10 main topics . Take the topic one for example, the most relevant terms I saw are love, bought, one, etc.
![](https://user-images.githubusercontent.com/77810354/109591507-a7946180-7b33-11eb-8eb9-1bb5054a6242.PNG)


### Observation:

Increasing the number of topics and words resulted in overlap topic bubbles. Here my parameters were num_topics = 10, passes = 15 and num_words = 5.

### Out put for the below input hyperparameters

num_topics = 10, id2word=dictionary, passes=15, alpha='auto', eta=0.01, no_below=3, no_above=0.8, num_words=5

![](https://user-images.githubusercontent.com/77810354/109593107-62bdfa00-7b36-11eb-8e88-ed78dcd21280.PNG)

![](https://user-images.githubusercontent.com/77810354/109594171-59359180-7b38-11eb-8122-afa630944b84.PNG)

coherence score deceresed with the above hyperparameters

![](https://user-images.githubusercontent.com/77810354/109593191-87b26d00-7b36-11eb-9ee0-37bc15bdfc24.PNG)

### Out put for the below input hyperparameters

num_topics = 5, id2word=dictionary, passes=15, alpha='auto', eta=0.1, no_below=3, no_above=0.8, num_words=10

![](https://user-images.githubusercontent.com/77810354/109593777-9ea58f00-7b37-11eb-856b-cf41b46e63ee.PNG)

### Cohererenc score for the above input hyperparameters

![](https://user-images.githubusercontent.com/77810354/109593781-a06f5280-7b37-11eb-9d8c-b0ff452f2501.PNG)

### Out put for the below input hyperparameters

num_topics = 4, passes=10, num_words=3

![](https://user-images.githubusercontent.com/77810354/109596024-70c24980-7b3b-11eb-9df8-0b88472ab525.PNG)

### Out put for the below input hyperparameters

num_topics = 6, passes=10, num_words=10

![](https://user-images.githubusercontent.com/77810354/109598664-b84ad480-7b3f-11eb-8263-dd7e29e3af14.PNG)

### Cohererenc score for the above input hyperparameters

![](https://user-images.githubusercontent.com/77810354/109598666-b97c0180-7b3f-11eb-92c5-04b53ac6ccfc.PNG)

### Out put for the below input hyperparameters

num_topics = 15, passes=10, num_words=4

![](https://user-images.githubusercontent.com/77810354/109599238-dd8c1280-7b40-11eb-87e0-4bd62eee5c44.PNG)

### Cohererenc score for the above input hyperparameters

![](https://user-images.githubusercontent.com/77810354/109599241-df55d600-7b40-11eb-80d4-2f258ea9c4f7.PNG)

### Analysis:

The pyLDAvis library is incredibly effective at conveying the trends between words and the topic distribution among documents in the corpus. I'd like to further adjust the parameters for this code and see what other topics we can generate. Since we was pleased with the results after lowering no_above, we might try increasing the number of topics. The hyperparameters I have used have value of num_topics = 4, passes=10, num_words=3 is found best of all.


### Video link

https://www.youtube.com/watch?v=Ujp7v11ogQU

Challenging task is to find the best model with more number of topics with out any overlap.