# ICP 10: Sentimental Analysis

## Tasks to be completed:

### Task1
### Sentimental Analysis

Sentiment analysis is a natural language processing technique used to determine whether data is positive, negative, or neutral. Sentiment analysis is often performed on textual data to help businesses monitor brand and product sentiment in customer feedback, and understand customer needs.

Running the source code

![](https://user-images.githubusercontent.com/77810354/114465423-b6e3e180-9bac-11eb-8521-7332eecc4c7d.PNG))

![](https://user-images.githubusercontent.com/77810354/114465422-b6e3e180-9bac-11eb-81ba-3543603a54aa.PNG)
![](https://user-images.githubusercontent.com/77810354/114465423-b6e3e180-9bac-11eb-8521-7332eecc4c7d.PNG)
## Task2

## **a.change the train/test ratio and compare your findings with the original train/test split (70/30). Explain why you are observing these changes (if any).**
Changing the ratio and analyzing the results

the ratio train 80% and test 20%. Also, the model is fitting more closely to data which is reflected in val_accuracy

![](https://user-images.githubusercontent.com/77810354/114466540-3c1bc600-9bae-11eb-8e6d-cabe27e4e14c.PNG)

![](https://user-images.githubusercontent.com/77810354/114467341-6752e500-9baf-11eb-9b56-670ce3cc9eee.PNG)


![](https://user-images.githubusercontent.com/77810354/114470397-6e302680-9bb4-11eb-913a-bdb7321f3a5e.PNG)



And for train 60% and test 40% less accuracy

![](https://user-images.githubusercontent.com/77810354/114465858-4ee1cb00-9bad-11eb-9070-21f43d55e45d.PNG)

![](https://user-images.githubusercontent.com/77810354/114466059-910b0c80-9bad-11eb-8f12-1e98e1bea6f9.PNG)

![](https://user-images.githubusercontent.com/77810354/114466149-af710800-9bad-11eb-93ce-13ebda1cc25b.PNG)

![](https://user-images.githubusercontent.com/77810354/114470463-8f911280-9bb4-11eb-8ebe-7f89b1fe7742.PNG)

**## b.Change the number of layers in the model by adding a layer and dropping a layer (you need to do both) and compare the results with original settings.**

## If we add more layers then the accuracy is very less comparatively 


![](https://user-images.githubusercontent.com/77810354/114475172-5c9f4c80-9bbd-11eb-82a4-f04a5774931f.PNG)

![](https://user-images.githubusercontent.com/77810354/114478828-c66f2480-9bc4-11eb-9447-18c60fed1be3.PNG)

![](https://user-images.githubusercontent.com/77810354/114498650-16141700-9bea-11eb-8d67-cd8110086244.PNG)

![](https://user-images.githubusercontent.com/77810354/114498651-16141700-9bea-11eb-8b1d-bd7cecea4cb4.PNG)

![](https://user-images.githubusercontent.com/77810354/114498653-16acad80-9bea-11eb-9c3d-6f1f96edddf1.PNG)

![](https://user-images.githubusercontent.com/77810354/114481550-6aa79a00-9bca-11eb-95e1-f58b83884133.PNG)

![](https://user-images.githubusercontent.com/77810354/114481551-6aa79a00-9bca-11eb-87fb-bcfd6d92a44f.PNG)

**## c.Change the dropout ratio in the model and compare results with the original configuration (drop out =0.5). Explain any observed changes.**

Dropout ratio of 0.8 resulted in good accuracy and there is no much difference in accuracy if we decrease the dropout ratio to 0.2

![](https://user-images.githubusercontent.com/77810354/114602689-852a5380-9c5c-11eb-8eda-a318d8920895.PNG)

![](https://user-images.githubusercontent.com/77810354/114602691-85c2ea00-9c5c-11eb-8ffb-42802bbd1d18.PNG)

![](https://user-images.githubusercontent.com/77810354/114602693-85c2ea00-9c5c-11eb-9b30-e33e864cdb0f.PNG)

![](https://user-images.githubusercontent.com/77810354/114602695-865b8080-9c5c-11eb-8fd8-d5d648911855.PNG)

![](https://user-images.githubusercontent.com/77810354/114602697-865b8080-9c5c-11eb-8e3a-d7806c373b62.PNG)

![](https://user-images.githubusercontent.com/77810354/114602698-865b8080-9c5c-11eb-94e0-2e1b65f152f7.PNG)

## **d.Reduce the sampling of negative and neutral tweets and train the model again and compare it performance with original model. **


Reducing sampling of negative and neutral tweets results in low accuracy.

![](https://user-images.githubusercontent.com/77810354/114602701-86f41700-9c5c-11eb-88e0-451bd6bc0041.PNG)

![](https://user-images.githubusercontent.com/77810354/114602705-86f41700-9c5c-11eb-9398-76b550b4db37.PNG)

![](https://user-images.githubusercontent.com/77810354/114602687-852a5380-9c5c-11eb-93ee-477602dd04aa.PNG)

![](https://user-images.githubusercontent.com/77810354/114612700-0f2be980-9c68-11eb-9b85-a028b2c19051.PNG)

![](https://user-images.githubusercontent.com/77810354/114612701-0fc48000-9c68-11eb-875d-eb27ecc90f64.PNG)

![](https://user-images.githubusercontent.com/77810354/114612689-0dfabc80-9c68-11eb-82ce-911fc596a46d.PNG)


## **e.Change the batch size and report the difference in model performance if any. **

Increasing the batch size results in good accuracy

![](https://user-images.githubusercontent.com/77810354/114612692-0e935300-9c68-11eb-8950-93183cebfc83.PNG)

![](https://user-images.githubusercontent.com/77810354/114612693-0e935300-9c68-11eb-944f-fc736bfa7f8d.PNG)

![](https://user-images.githubusercontent.com/77810354/114612695-0f2be980-9c68-11eb-9f7a-d1e99a42c8e5.PNG)

![](https://user-images.githubusercontent.com/77810354/114612698-0f2be980-9c68-11eb-9e03-fd43e2f36a06.PNG)

f.Report all the changes into a tabular form for easy comparison.

![](https://user-images.githubusercontent.com/77810354/114622859-24a71080-9c74-11eb-9210-d40e28f25a74.PNG)
