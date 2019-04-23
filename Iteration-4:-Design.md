# 1.Introduction
## Purpose of the system
* The main goal of this system is to protect users from the harmful effects of the phone
* Reduce people's social media usage
* To use our time effectively and healthy
* Reduce the number of social media addicts
* Reduce system cost

## Design goals
* We aim to use an effective memory
* We are planning to do this without reducing the memory of the device we are using
* We aim to calculate the display time in the background in this way, the system will change the size of the original tree
## Definitions, acronyms, and abbreviations
* Register Page : On this page we save users to the system.
* Log-in Page: User login to the system.
* Home-Page: All our images and percentages are on this page
* Settings Page : Application settings can be changed on this page.
        
## References
* https://www.projectmanagementdocs.com/template/project-documents/system-design-document/#axzz5lXT1Dwyw

## Overview
In short, we aim to minimize the use of people in this project and to familiarize the user with this virtual tree growing in the background. Thanks to our program, we will prevent users from receiving radiation and if we can expand our project, we will also benefit nature.

# 2.Current software architecture
 ## Multiple Layer Architecture
For example, the user does not contact the direct database. There is an occasional application server and operations take place on it. Allows the user to communicate with the server when the database is in need. Advantageously, it provides more comfortable maintenance than two-layer, it supports the number of users without any problems. The disadvantage is that development and testing are more complex, with slower performance than two-layer because of the interlayer.



# 3.Proposed software architecture
* J2EE = Java's multi-layered application development standard. A large number of machines, servers, and the environment of the environment for a compatible work environment. It consists mostly of three layers.

## Overview
Our application is useful for environment and social media addicts. The desired applications are selected according to the person's usage. The less user uses the applications he / she chooses, the more wood wins.
## Subsystem decomposition

![WhatsApp Image 2019-04-23 at 21 20 58](https://user-images.githubusercontent.com/33146580/56606279-847ef980-660e-11e9-9628-b1e9c0a304d4.jpeg)

## Hardware/software mapping

To implement the main design of our project, we use Java as the programming language. We use the Android Studio Platform to improve our project. The user will use Social Green on a mobile device.
## Persistent data management
The system uses SQLite.SQLite helps us to get rid of TCP / IP connection processes in other databases by creating a local database in our project.

![WhatsApp Image 2019-04-23 at 21 55 16](https://user-images.githubusercontent.com/33146580/56608105-b4300080-6612-11e9-9d19-0eb72c9ea589.jpeg)


## Access control and security
The system maintains security by distinct usernames and passwords that defined by users and keeping their informations in the database.
## Global software control


![WhatsApp Image 2019-04-23 at 22 18 40](https://user-images.githubusercontent.com/33146580/56609460-d70fe400-6615-11e9-821b-eefe6ff037ea.jpeg)

## Boundary conditions
Boundary conditions One of the main bids of the Boundary Conditions is to underline how the entire system can be launched. At first, only the database and server mechanism should work because this is the first thing to do from the user. And if the user can click on the login button, the application should run. If the application works before user input, the percentages will not be determined.
# 4.Subsystem services
# Glossary
* Java : Programming Language

