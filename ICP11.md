# ICP IS ABOUT CREATING A MODEL USING HYPER PARAMETERS

# Introduction:

## Deep Learning is becoming a very popular subset of machine learning due to its high level of performance across many types of data. A great way to use deep learning to classify images is to build a convolutional neural network (CNN). The Keras library in Python makes it pretty simple to build a CNN.
## Performed the following tasks

## 1)Use the source code for CIFAR10 and run it on a different data set and reported the following:
## a)accuracy of the model
## b)Describe the Data set
## c)Hyperparameters that you have used 
## d)Any other observation that you have made

# a)accuracy of the model

![](https://user-images.githubusercontent.com/77810354/115271851-636d1880-a103-11eb-8b0a-53b50bab76a2.PNG)

![](https://user-images.githubusercontent.com/77810354/115271986-85669b00-a103-11eb-82ed-7ec3818ee758.PNG)

The accuracy of the model is comparatively less when we use the cifar10 data set.

# b)Describe the Data set

CIFAR-10  is an established computer-vision dataset used for object recognition. It is a subset of the 80 million tiny images dataset and consists of 60,000 32x32 color images containing one of 10 object classes, with 6000 images per class. It was collected by Alex Krizhevsky, Vinod Nair, and Geoffrey Hinton.

The CIFAR-10 dataset consists of 60000 32x32 color images in 10 classes, with 6000 images per class. There are 50000 training images and 10000 test images.

The dataset is divided into five training batches and one test batch, each with 10000 images. The test batch contains exactly 1000 randomly selected images from each class. The training batches contain the remaining images in random order, but some training batches may contain more images from one class than another. Between them, the training batches contain exactly 5000 images from each class.

The classes are completely mutually exclusive. There is no overlap between automobiles and trucks. "Automobile" includes sedans, SUVs, things of that sort. "Truck" includes only big trucks. Neither includes pickup trucks.

# IMPLEMENTATION

## Importing dataset from keras.io

![](https://user-images.githubusercontent.com/77810354/115276041-2f482680-a108-11eb-823c-40bd8516852b.PNG)

Reduce our input from 3072-> 1024->784 -> 512 -> 256 -> 128 -> 64, encoder path
then expand it back up 64 -> 128 -> 256 -> 512 -> 784, decoder path

![](https://user-images.githubusercontent.com/77810354/115276403-96fe7180-a108-11eb-9ecb-1dbc27da11cb.PNG)

![](https://user-images.githubusercontent.com/77810354/115276854-2d329780-a109-11eb-8e10-23dc649a8fb1.PNG)

Changed Parameters according to the model

# Creating Encoder

reducing our input from 3072-> 1024-> 784 -> 512 -> 256 -> 128 -> 64 (encoder path), then expand it back up 64 -> 128 -> 256 -> 512 -> 784(decoder path).

![](https://user-images.githubusercontent.com/77810354/115277441-e85b3080-a109-11eb-8f22-cf576c2396e9.PNG)

![](https://user-images.githubusercontent.com/77810354/115277442-e85b3080-a109-11eb-846f-60c2e1cd7257.PNG)

# ADAM optimizer

![](https://user-images.githubusercontent.com/77810354/115278291-e5ad0b00-a10a-11eb-9db0-35a0989d2a44.PNG)

## We’ll be using the simpler Sequential model since our CNN will be a linear stack of layers.

Changed accordingly
num_filters = 8
filter_size = 5
pool_size = 3

![](https://user-images.githubusercontent.com/77810354/115278474-1ab95d80-a10b-11eb-96b0-c9f39fcd45a0.PNG)

![](https://user-images.githubusercontent.com/77810354/115279103-e4301280-a10b-11eb-8ad4-25e2db280989.PNG)

## Model Predictions:

![](https://user-images.githubusercontent.com/77810354/115279509-72a49400-a10c-11eb-96b5-f52bd781ec6a.PNG)

![](https://user-images.githubusercontent.com/77810354/115279699-a54e8c80-a10c-11eb-8ff3-652752372385.PNG)

## Challenges faced:

If we are Predicting 20 Imahes, Corresponding labels are not matching with the prediction labeling.

## Video Url:

https://www.youtube.com/watch?v=CN0_q1SeVbc



