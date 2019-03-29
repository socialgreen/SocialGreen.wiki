# Team Members
* Nurseli BAL 201611656
* Özlem Simay CELKAN 201511009
* Öznur ÖZTÜRK 201511045
* Mert KIZILDAĞ 201411032

# Table of Contents
* [Vision Statement](https://github.com/socialgreen/SocialGreen/wiki/Iteration-2:Design#vision-statement)
* [Feature List](https://github.com/socialgreen/SocialGreen/wiki/Iteration-2:Design#feature-list)
* [Domain Analysis](https://github.com/socialgreen/SocialGreen/wiki/Iteration-2:Design#domain-analysis)
* [UML Class Diagram](https://github.com/socialgreen/SocialGreen/wiki/Iteration-2:Design#uml-class-diagram)
* [UI Sketches](https://github.com/socialgreen/SocialGreen/wiki/Iteration-2:Design#ui-sketches)
* [Key Use Cases](https://github.com/socialgreen/SocialGreen/wiki/Iteration-2:Design#key-use-cases)
* [Architecture](https://github.com/socialgreen/SocialGreen/wiki/Iteration-2:Design#architecture)

# Vision Statement
  In our daily lives, we have lots of work to do by focusing. And there are also many reasons to improve our focus. One of the most practical reasons is in dealing with social media. We are inspired by an application that has been created in America named “Forest”. The name of this application in Turkey is “SocialGreen”. It seems possible that we can reduce people's use of social media and contribute to an increase in contact with nature.

# Feature List
* Registration System
  * In registration system you have to fill some necessary informations to use this program, such as name, surname and email. 
* Login Page
  * This is the page that will be opened after the user signs up. The user logs in by entering the e-mail address and the password.
* Application Home Screen
  * There will be some buttons. One shows the percentage, the other one shows number of tree, and the other one at the top shows the settings.
* Usage percentages Page
  * This page will Show the use of data of social media.
* Settings Page
  * There is a button that will Show the profile of the user. The user can handle the notifications by using this settings. And also the user can logout using this button.
* All Account Page
  * This page will be managed by the admin. It will Show the e-mail and the password.

# Domain Analysis
  Our app will be relevant within the people that are addicted to social media but also are nature lovers :) . Within the app, the user’s relevant info will be the percentage of the tree by not using the social media a lot, the data about the use of social media meaning that they can see the use of the social media with a graphic weekly. If the user starts using the social media again, the percantage will decrease according to the time they spend on social media. Another thing is that they can see the number of tree that they have made real :). After the tree is completed, another tree will occur and the user starts to feed the new tree. Let's suppose that we attempt to use social media. Then, there will be a warning message about losing the tree in our app. If the user follows the rules, then decreasing will stop and our app will work normally. We will use react front-end framework for this applicaiton. And for back-end we are going to use javascript and visual studio code as an editor. The tools we will be using are NPM. We downloaded these tools from the terminal. Finally, the database we will be using is SQLite. This project is the variation of an existing application called Forest. The difference is that users don't need to open the application, but instead it will be open in the background. If users open their phones, the application will decrease the percentage of the tree.
# UML Class Diagram

![image](https://user-images.githubusercontent.com/38920014/55239919-bf2c8680-5248-11e9-82f6-2eb6e3d84c43.png)

# UI Sketches

![image](https://user-images.githubusercontent.com/33146580/55236664-83da8980-5241-11e9-86f5-593840b1444b.png)
![UI Sketch](https://user-images.githubusercontent.com/48414530/54428905-0b97a280-4730-11e9-9a83-b5f44552a358.png)

# Key Use Cases
* Record
  * User registers to the application
  * User creater a new profile
  * User can develop its profile
  * User can edit or delete information
# Architecture
  * The tool we are going to be using is Daewon sync. Thus, the application will run at background.
  * We will benefit from the open source ability of Android studio and will get the data of Data usage in our androids and convert the data to percantage based on mb.
  * We will store the user data using SQLite database supported by Android Studio. We will avoid the loss of data by storing these data.

# Backend 
    * Android Studio
    * Java
# Frontend
    * Android Studio
    * Xml
# Deployment
    * Google Play Store
# Database
    * SQLite
# Frameworks
    * SQLiteDatabase package for Android Studio  şşşokoşlk