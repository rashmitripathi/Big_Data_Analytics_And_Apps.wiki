## 1 Write a spark program for the following Machine Learning Tasks.  

Create your own dataset for Image Classification Problem. Use the workflow as discussed in the Tutorial 4 Session using Decision Tree Algorithm. Report the accuracy and confusion matrix obtained.Include a brief description of your dataset and purpose behind image classification problem

As part of this program, I have selected the following broad categories of various images for user liking on house interior decoration.

### Scenario: 

User is shown multiple home interior decoration ideas and based on their liking, we can select the images which are more likely to cater the particular set of users.Users can be categorized as simple, trendy, modern, classic. 

### Image categories used are:

  val IMAGE_CATEGORIES = List("sofa","chair", "table", "wall","plant","guitar", "lamp", "basket","clock","mobile")

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%204/documentation/Image_categories.JPG)
  

### Images used are for testing:

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%204/documentation/Images.JPG)

### Images used for training:

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%204/documentation/trainimages.JPG)


### Confusion matrix and Accuracy obtained:

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%204/documentation/cnfusionmatrix.JPG)


## 2.	Google Conversion API:

## Build a simple application to have a conversion about the summary you had generated about your video in Lab Assignment 


As part of this, I have used API.AI and deployed the JAR on Heroku. Then the same webhook URL has been used at API.ai.


Heroku Deployment procedure as shown below:

Create Heroku app at command  prompt.

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%204/documentation/herokuclient.JPG)

Checked deployment at end site and then webhook URL

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%204/documentation/herokuapppage.JPG)



![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%204/documentation/herokuURL.JPG)


Associated webhook URL to API.AI

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%204/documentation/herokuonapi.JPG)


### Intents described are:

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%204/documentation/Intents.JPG)

[Intents Source code](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/tree/master/Assignment%204/Source/VideoAssistant/intents)


### Entity described is:

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%204/documentation/entity.JPG)


[EntitySource code](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%204/Source/VideoAssistant/entities/VideoSummary.json)


### Conversation Screenshots

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%204/documentation/Conversation1.JPG)


![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%204/documentation/Conversation2.JPG)


![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%204/documentation/Conversation3.JPG)

![](https://github.com/rashmitripathi/Big_Data_Analytics_And_Apps/blob/master/Assignment%204/documentation/Conversation4.JPG)

### References:

Class Tutorial
