# **TABLE OF CONTENTS**

**1.	INTRODUCTION**

**1.1.	Purpose**

**1.2.	Scope of Project**

**1.3.	Glossary**

**1.4.	References**

**1.5.	Overview of the Document**

**2.	OVERALL DESCRIPTION**

**2.1.	Product Perspective**

**2.1.1.	Development Methodology**

**2.2.	User Characteristic**

**2.2.1.	Participants**

**2.2.2.	Admin**

**3.	REQUIREMENTS SPECIFICATION**

**3.1.	External Interface Requirements**

**3.1.1.	User Interfaces**

**3.1.2.	Hardware Interfaces**

**3.1.3.	Software Interfaces**

**3.1.4.	Communications Interfaces**

**3.2.	Functional Requirements**

**3.2.1.	Profile Mangament Use Case**

**3.2.2.	Draw Use Case**

**3.3.	Performance Requirements**

**3.4.	Software System Attributes**

**3.4.1.	Portability**

**3.4.2.	Performance**

**3.4.3.	Usability**

**3.4.4.	Adaptability**

**3.4.5.	Scalability**

**3.5.	Safety Requirements**

**4.	REFERENCES**


# List Of Figures

**Figure 1 Profile Management Use Case Diagram**

**Figure 2 Draw Use Case Diagram**
























# 1.Introduction

# 1.1	Purpose

The purpose of this document is to describe serch by sketch. This project’s aims are to guess what the user has drawn and search it on the web. This document will identify the software functinalities and give information about the requirements. However, the SRS document shows how to use the application.

# 1.2	Scope of Project

Sketch has always been an important tool for communication since the ancient times. Even nowadays everyone can communicate by sketch even if they don’t talk the same language. There are not enough programs that are efficient for sketch.
The purpose of Search by Sketch project is to design an application that searches the sketches drawn by users on the web. For the project to be used by more audiences we have designed the application in android. [1]“Android gives developers a way to develop unique, creative applications and get those applications in the hands of customers.”.

In this project,  there are 2 actors which are participant and admin. When the application runs participant can select to start drawing and then if the application fails to find a result or the result is incorrect participant can give an opinion on what the sketch is. When admin runs the application he/she has 3 options which are login, exit or check. The admin can login into the application to check whether the user entered opinions are true or false. Then admin and participant both have the option to exit the program.





# 1.3	Glossary

**Term**	Definition

**Participant**	The user who uses the application and draws a sketch

**Database**	Collection of images that we store to compare with the sketch

**Android**	An operating system that runs on mobile phones

**Stakeholders**	Any person who has contribution in the project

# 1.4	References

1.	Rick Rogers, John Lombardo, Zigurd Mednieks, and Blake Meike. 2009. Android Application Development: Programming with the Google SDK (1st ed.). O'Reilly Media, Inc..

# 1.5	Overview of the Document

The second part of the document describes functionalities of Search By Sketch. Requirements are described in Requirement Specification Chapter.

This chapter will explain the functionalities to software developers.The first part of this document is written for people which don’t know software development and the second part of this document is for software developers.

# 2.OVERALL DESCRIPTION

# 2.1 Product Perspective

Search by Sketch is an android application that aims to find best match for the sketch the user draws. This application will be suitable for all ages.

# 2.1.1 Development Methodology

We plan to use Scrum when developing this project. Scrum is agile development methodology developed by Ken Scwhaber. Its goal is to dramatically improve productivity in small teams. [1],[2] According to Coplien and Brooks works shows us small teams can work more effectively with Scrum.

In scrum the project is divided into sprints. All sprints must be equal length. Because of divided sprints it is easier to look back on your work and correct. Scrum has weekly meetings which take about 15 minutes so this helps on finishing the project in time. By looking at the facts Scrum is the most ideal methodology to use in this project.

 # 2.2 User Characteristics

 # 2.2.1. Participants

**2.2.1.1** Participant must read and understand English Language because language of our application is English

 **2.2.1.2** Participant must know how to use an android mobile phone

**2.2.1.3** Participant must be able to draw a sketch


# **2.2.2** Admin

**2.2.2.1** Admin must read and understand English Language because language of our application is English

**2.2.2.2** Admin must know how to use an android mobile phone

**2.2.2.3** Admin must know how to develop software

# 3. Requirements Specification

# 3.1.1 User Interfaces

The user interface will be work on Android

# 3.1.2 Hardware Interfaces

The application requires an android mobile phone that must have a touchscreen. Also the application requires internet connection.

# 3.1.3 Software Interfaces

The application requires internet connection in order to be able to perform a search on the web.

# 3.1.4 Communications Interfaces

There are no external communications interface requirements.

# 3.2 Functional Requirements

# 3.2.1 Profile Management Use Case

**Use Case:**

•	Draw

•	Login as Admin

•	Exit

  <img src="https://i.hizliresim.com/1GXm71.png" width="350" height="450">

__Figure 1 Profile Management Use Case Diagram__



**Brief Description:**

In profile Management diagram (Figure 1) shows the basic operations where the participant and admin enter the system. Participant and Admin are able to use Exit funtion. Also participant can use the Draw function and Admin can use the  Login As Admin funtion.

**Initial Step by Step Description:**

**1**	Participant can Draw without logging in to the system.

**2**	Admin can login into system using username and passsword.

**3**	Participant and Admin can both use the Exit function to exit the system.



# 3.2.2 Draw Use Case

**Use Case:**

•	Draw a Sketch

•	Clear Screen

•	Give an opinion on Sketch

•	Check Opinion


<img src="https://i.hizliresim.com/7y4EQr.png" width="350" height="450">
 
**Figure 2 Draw Use Case Diagram**

**Brief Description:**

Figure 2 is a draw use case diagram.In this use case diagram participant enter draw a sketch mode,  he/she can draw a sketch. If the  participant wants to draw another sketch he/she will be able to clear the screen with clear screen option. If participant thinks the match is wrong  or there are no mathes,  he/she can give opinion about what the sketch is. Admin will check the opinions given by participants.

**Initial Step by Step Description:**

**1**	If participant selects Draw a Sketch button, he/she can start to draw a sketch

**2**	If participant selects Clear Screen button, screen will be cleared.

**3**	If participant selects Give an Opinion button, he/she will be able say what the sketch is

**4**	If admin selects Check Opinion button, he/she will be able to decide if the opinion inputs from participants are true or false.

# 3.3 Performance Requirements

The android mobile phone must have the minimum requirements for the application to run:

**1.** Screen Size : 3.5”  or bigger
**2.** CPU: 1 Ghz Cortex-A9 or better
**3.** RAM 512mb or better
**4.** Touch screen
**5.** Internet Connection
**6.** Operating System: Android 4.1.2 or better




# 3.4 Software System Attributes

# 3.4.1 Portability

Search by Sketch is designed for android mobile phones using Android Studio.The application can be adjusted to run on other mobile operating systems like IOS or Windows with basic adjustments.

# 3.4.2 Performance

The calculation time of Search by Sketch depends on the performance of the mobile phone and the quality of internet connection.

# 3.4.3 Usability

•	For each sketch, the application will bring 7 results.

•	When the application fails to find a result the participant can give an opinion.


# 3.4.4 Adaptability

Since no data is acquired and saved from the program there is no adaptability requirement.

# 3.4.5 Scalability

Since only one participant uses the system at a time, there is no scalability requirement.

# 3.5 Safety Requirement

You should not use Search by Sketch for long hours at a time. Looking at the screen for long hours can cause eye disorders. Search by Sketch should not be used while driving a vehicle or walking in the streets.

# 4.REFERENCES

[1]. J.O. Coplien, “A Generative Development-Process Pattern Language,” Pattern Languages of Program Design, J.O. Coplien and D.C. Schmidt, eds., Addison-Wesley, New York, 1995, pp. 184–237. 

[2]. F.P. Brooks, The Mythical Man-Month: Essays on Software Engineering, Addison-Wesley, New York, 1995.
