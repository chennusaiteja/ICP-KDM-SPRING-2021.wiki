# TF-IDF = Term Frequency (TF) * Inverse Document Frequency (IDF)

Terminology
t — term (word)
d — document (set of words)
N — count of corpus
corpus — the total document set

TF-IDF is a statistical measure that evaluates how relevant a word is to a document in a collection of documents. This is done by multiplying two metrics: how many times a word appears in a document, and the inverse document frequency of the word across a set of documents.

The term frequency of a word in a document. There are several ways of calculating this frequency, with the simplest being a raw count of instances a word appears in a document. Then, there are ways to adjust the frequency, by length of a document, or by the raw frequency of the most frequent word in a document.The inverse document frequency of the word across a set of documents. This means, how common or rare a word is in the entire document set. The closer it is to 0, the more common a word is. This metric can be calculated by taking the total number of documents, dividing it by the number of documents that contain a word, and calculating the logarithm.

TF (Term Frequency) – In the context of term and document, TF is defined as the number of times a term appears in a document. Term and Document are independent variables and TF is dependent on these. Let us denote TF as a function of term (t) and document (d) : TF(t,d).

DF (Document Frequency) – In the context of term and all the documents in corpus, DF is defined as the number of documents that contain the term. Term and Document Corpus are independent variables and DF is dependent on these. Let us denote DF as a function of term (t) and document corpus (D) : DF(t,D).

**Screenshot of the GitHub repository **
<img src="https://user-images.githubusercontent.com/77810354/108794511-d3e83500-75ab-11eb-8b25-f509c56ed525.PNG" alt="alt text" width="700" height="350">

**Screen shots of code and Data analysis tasks**
Creating 5 separate text files containing text data (blogs,news articles etc)and perform the following Tasks:

Reading the text files from the path /content/news/t1.txt

<img src="https://user-images.githubusercontent.com/77810354/108794515-d480cb80-75ab-11eb-91a8-65a433565ea4.PNG" alt="alt text" width="700" height="350">

**a.Find out the top10 TF-IDF words for the above input.**

**Finding the top 10 TF- IDF words from the above 5 text files(t1.txt, t2.txt,t3.txt, t4.txt, t5.txt)**

using sklearn library which has inbuilt Tfidf vectorizer class which can generate tfidf for given corpus

<img src="https://user-images.githubusercontent.com/77810354/108794518-d5196200-75ab-11eb-819e-803f4ca851a4.PNG" alt="alt text" width="700" height="350">

**b.Find out the top10 TF-IDF words for the lemmatized input**

Finding the top 10 TF- IDF words from the above 5 text files(t1.txt, t2.txt,t3.txt, t4.txt, t5.txt)for lemmatized input
Using nltk library for tokenization 
nltk.word_tokenize method used to tokenize the words.

<img src="https://user-images.githubusercontent.com/77810354/108794523-d64a8f00-75ab-11eb-91a2-8639339ba3fc.PNG" alt="alt text" width="700" height="350">

**output**

<img src="https://user-images.githubusercontent.com/77810354/108794526-d6e32580-75ab-11eb-9f8d-56a4d12aeaf8.PNG" alt="alt text" width="700" height="350">

c.Find out the top10 TF-IDF words for the n-gram based input.

Here we are converting data in to N- gram and passing it as input to find the top10 TF-IDF words  from the five text files

<img src="https://user-images.githubusercontent.com/77810354/108794529-d8145280-75ab-11eb-930e-75daf44d4651.PNG" alt="alt text" width="700" height="350">

**output**

<img src="https://user-images.githubusercontent.com/77810354/108794533-d8ace900-75ab-11eb-87a1-64a5ec831592.PNG" alt="alt text" width="700" height="350">


**Simple spark program to read a dataset and find the W2V similar words (words with higher cosine similarity) for the Top10 TF-IDF Words**


<img src="https://user-images.githubusercontent.com/77810354/108794536-d9457f80-75ab-11eb-921b-593d400930ae.PNG" alt="alt text" width="700" height="350">

Word Embedding is a language modeling technique used for mapping words to vectors of real numbers. It represents words or phrases in vector space with several dimensions. Word embeddings can be generated using various methods like neural networks, co-occurrence matrix, probabilistic models, etc.

Word2Vec consists of models for generating word embedding. These models are shallow two layer neural networks having one input layer, one hidden layer and one output layer.

**a.Try without NLP**


<img src="https://user-images.githubusercontent.com/77810354/108794538-da76ac80-75ab-11eb-90b0-eee7617658f8.PNG" alt="alt text" width="700" height="350">

**b.Try with Lemmatization**


**finding  the W2V similar words (words with higher cosine similarity) for the Top10 TF-IDF Words with Lemmatization **

Lemmatization is a process of removing inflectional endings only and to return the base or dictionary form of a word, which is known as the lemma.

<img src="https://user-images.githubusercontent.com/77810354/108794542-dba7d980-75ab-11eb-8150-45c9de9b3483.PNG" alt="alt text" width="700" height="350">

<img src="https://user-images.githubusercontent.com/77810354/108794500-d0ed4480-75ab-11eb-8288-8fff7ffd53d4.PNG" alt="alt text" width="700" height="350">

**output:**

<img src="https://user-images.githubusercontent.com/77810354/108794486-ce8aea80-75ab-11eb-9c5e-f9eb1837fbb7.PNG" alt="alt text" width="700" height="350">

**c.Try with NGrams**

**Bigrams: Bigram is 2 consecutive words in a sentence. E.g. “The boy is playing football”. The bigrams here are:**

Example:

The boy
Boy is
Is playing
Playing football

**Trigrams: Trigram is 3 consecutive words in a sentence. For the above example trigrams will be:**

Example:

The boy is
Boy is playing
Is playing football

<img src="https://user-images.githubusercontent.com/77810354/108794506-d21e7180-75ab-11eb-9c62-aecc99f7fa44.PNG" alt="alt text" width="700" height="350">

**output:**

<img src="https://user-images.githubusercontent.com/77810354/108794509-d2b70800-75ab-11eb-8cb8-62c892691f8e.PNG" alt="alt text" width="700" height="350">


**Video link:**

https://youtu.be/4e7OV6euXhY

Challenging task is to pass different kinds of input data like N-gram, Lemmatization and etc...

