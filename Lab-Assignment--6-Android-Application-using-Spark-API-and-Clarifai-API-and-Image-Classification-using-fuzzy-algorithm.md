## 1.Write a spark program for the following Machine Learning Task.  
##Create your own dataset for Image Classification/Object Detection Problem. Handle fuzzy classification/object detection task using at least two classification algorithms (e.g., Decision Tree, Random Forest, Naïve Bayes). Report the accuracy and confusion matrix obtained.

As part of this, we have used Decision Tree and Random Forest for image classification and object detection.Fuzzy classification is the process of grouping elements into a fuzzy set.Fuzzy sets are sets whose elements have degrees of membership. The cartoon video is processed against JPG images as shown in below screenshots:

### Input Data

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%206/documentation/inputdata.JPG)

### Object Detection

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%206/documentation/feature1.JPG)


![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%206/documentation/feature2.JPG)

### Feature extraction for cartoon.jpg file

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%206/documentation/cartoonFeature.JPG)

### Confusion Matrix and Accuracy using Random Forest

### Accuracy is 33%

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%206/documentation/ConfusionMatrixUsingRF.JPG)

### Confusion Matrix and Accuracy using Decision Tree

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%206/documentation/ConfusionMatrixUsingFuzzy.JPG)


##2.Write an Android application 
## 1)	Image classification (fuzzy) and object detection through the Spark API  

I have done it using Ionic framework as there was ajax request to localhost. The same has been tested for both android and ios platform. Image classfication has been done using Random forest algorithm and Server returned the image prediction accordingly.


### HomePage:
![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%206/documentation/homeSpark.JPG)


### Running Spark API on android:
![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%206/documentation/Running.JPG)

### Output:

### Correct Prediction using Spark API:
![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%206/documentation/correctPrediction.JPG)

### Incorrect Prediction using Spark API:
![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%206/documentation/wrongPrediction.JPG)


## 2)	Image classification/object detection using Clarifai API https://www.clarifai.com/api

The following source code uses Clarifai API for Image Classification.

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%206/documentation/sourcecode.JPG)

###Clarifai Android Output

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%206/documentation/clarifyandroidOutput.JPG)

### Home Page:

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%206/documentation/1%20(1).png)


### Loading Images from Gallery :

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%206/documentation/1%20(2).png)


### Output:

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%206/documentation/1%20(3).png)

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%206/documentation/1%20(4).png)

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%206/documentation/1%20(5).png)



### References

Class tutorial


