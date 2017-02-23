## 1.	Spark Programming:  
Write a spark program for the following Machine Learning Task.  
Create your own dataset for Image Classification Problem. Use the workflow as discussed in the Tutorial 4 Session using any classification algorithm (e.g., Random Forest, Naïve Bayes) excluding Decision Tree. Report the accuracy and confusion matrix obtained.

The data set chosen for this different types of cars like  as shown below:

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%205/documentation/category.JPG)


This will help us in understanding which type of cars are more popular in users based upon their selection.

The image data set is divided into training and testing data- 

        75% of the data set is considered as training data
        25% of the data is considered as test data. 

Images are classified using ### Random Forest algorithm. 

Test Images:

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%205/documentation/inputtestimages.JPG)

Training Images:

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%205/documentation/TrainImages.JPG)

Below are key descriptors for the same:


### Generated Histogram as:

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%205/documentation/histogram.JPG)


### Confusion Matrix as:

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%205/documentation/confusionmatrix.JPG)

### Accuracy is :  .107


The test data will be given as the input to the model and accuracy is determined.


The test error is the range 0.03 to 0.09

Below are the screenshots for num trees and and squared errors

Accuracy is: .107

## 2.	Client Application using Spark API 
Write a client application using the Spark API to connecting between Spark and your client. Your client can be either Web application or Android application.

As part of this, I selected to classify weather images and given it as input to Image Classifier Scala program.

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%205/documentation/SimpleServerRunning.JPG)

Front End: (making ajax call to Scala program)

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%205/documentation/UI.JPG)

### Correct Predictions:

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%205/documentation/output1.JPG)

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%205/documentation/output2.JPG)

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%205/documentation/output3.JPG)

### Wrong Predictions

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%205/documentation/output4.JPG)

## 3.	Google Conversion Actions API 
Build a simple application to have a conversion using Google Conversation Actions API about the summary you had generated about your video. 

### (Already done in Lab Assignment 4)

Refer below link  for more information:

https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/wiki/Lab-Assignment-4--Confusion-Matrix-for-Image-Classfication-&-Google-Conversational-App

## References

Class Tutorial
