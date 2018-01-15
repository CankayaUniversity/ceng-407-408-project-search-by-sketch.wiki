# ÇANKAYA UNIVERSITY
# FACULTY OF ENGINEERING
# COMPUTER ENGINEERING DEPARTMENT


## Project Report
## Version 1


### CENG 407
### Innovative System Design and Development I

### SEARCH BY SKETCH


Berke EREN
201311019

Burak ALIM
201211301

Emre Doğan ÇAKIR
201311011

### Advisor: Assist. Prof. Dr. Engin DEMİR
 
### Table of Contents

Table of Contents	1

Abstract	4

Özet	4

1.	Introduction	4

1.1	Problem Statement	4

1.2	Background or Related Work	4

1.3	Contribution	4

2.	Literature Search	5

3.	Software Requirements Specification	6

3.1.Introduction	6

3.1.1 Purpose	6

3.1.2 Scope of Project	6

3.1.3 Glossary	7

3.1.4 References	7

3.1.5 Overview of the Document	7

3.2.OVERALL DESCRIPTION	7

3.2.1 Product Perspective	7

3.2.1.1 Development Methodology	8

3.2.2 User Characteristics	8

3.2.2.1. Participants	8

3.2.2.2 Admin	8

3. Requirements Specification	9

3.1.1 User Interfaces	9

3.1.2 Hardware Interfaces	9

3.1.3 Software Interfaces	9

3.1.4 Communications Interfaces	9

3.2 Functional Requirements	10

3.2.1 Profile Management Use Case	10

3.2.2 Draw Use Case	11

3.3 Performance Requirements	13

3.4 Software System Attributes	13

3.4.1 Portability	13

3.4.2 Performance	13

3.4.3 Usability	13
3.4.4 Adaptability	14

3.4.5 Scalability	14

3.5 Safety Requirement	14

4.REFERENCES	14

5.	Software Design Description	15

5.1.INTRODUCTION	15

5.1.1. PURPOSE	15

5.1.2 Scope	15

5.1.3 Glossary	16

5.1.4 Overview of Document	16

5.1.5 Motivation	16

5.2. ARCHITECTURE DESIGN	16

5.2.1 Architecture Design of Simulation	17

5.2.2.1 Profile Management	17

5.2.2.2 Draw Menu	17

5.3.REFERENCES	18

Conclusions	19

Acknowledgement	19


 
### Abstract

Sketch has always been an important tool for communication since the ancient times. Even nowadays everyone can communicate by sketch even if they don’t talk the same language. Sketch determination is a very common and difficult problem in developing. In this project, we will develop a program which gets a draw from user, recognizes the sketch and shows real images of this sketch to user by searching on web.

### Key words: 

Search by sketch, user interface, label verification, classification algorithm

### Özet

Eskiden bu yana, Eskiz her zaman iletişim için önemli bir araç olmuştur. Hatta günümüzde herkes, aynı dili konuşmasa bile eskizlerle iletişim kurabilir. Eskiz tayini gelişmekte olan çok yaygın ve zor bir sorundur. Bu projede, kullanıcıdan bir çizim çeken, çizimi tanıyan ve web üzerinden arama yaparak bu eskizin gerçek görüntülerini kullanıcıya gösteren bir program geliştireceğiz.

### Anahtar kelimeler:

Eskiz, kullanıcı arabirimi, etiket doğrulama, sınıflandırma algoritması ile arama

 
### 1.	  Introduction

### 1.1	Problem Statement

Sketch has always been an important tool for communication since the ancient times. Even nowadays everyone can communicate by sketch even if they don’t talk the same language. There are not enough programs that are efficient for sketch. The purpose of Search by Sketch project is to design an application that searches the sketches drawn by users on the web. For the project to be used by more audiences we have designed the application in android. [1]“Android gives developers a way to develop unique, creative applications and get those applications in the hands of customers.”.

### 1.2	Background or Related Work

There are some independent companies that did this like Sketch Search. Sketch Serach is an android app which is developed by John Collomosse. However, there some companies who work on search by sketch. For example, Google have a web site for this. Also, Microsoft developed a software which called MindFinder. 

### 1.3	Contribution

We are group of people which are senior students in computer engineering department in CANKAYA UNIVERSITY. We are interested in android programming. We aimed to combine our researches and android technology with leadership of our advisor. So in order to increase our knowledge in this field, we will learn Android Studio which is a program to make applications for Android operating systems. 

### 2.	Literature Search

### 2.1. Android Software Development Kit

Android software development kit(SDK) includes tools to develop applications for Android platform [1]. When Android gets an update, a new SDK is released. Android SDK can be used on Windows versions which are later than XP, Linux and Mac OS X. Best way to use android development tools(ADT) is using an integrated development environment(IDE). The recommended IDE is Eclipse. Since Android applications are written in Java code, a user should have the Java Development Kit (JDK) installed.

### 2.2. Java Programming Language

Java is a computer programming language which is concurrent, class-based and object-oriented. Java is a very common programming language for application developers, because once you write a program, it can be run anywhere. Java was orginally developed by James Gosling at Sun Microsystems which is known as Oracle and released in 1995[2].

### 2.3. Reference(s)

[1]"Tools Overview". Android Developers. July 21, 2009.

[2]"Programming Language Popularity". langpop.com. October 25, 2013. Archived from the original on January 16, 2009. Retrieved April 2, 2015. Normalized Comparison: 1st C, 2nd Java, 3rd PHP
 
### 3.	Software Requirements Specification

### 3.1.Introduction

### 3.1.1 Purpose

The purpose of this document is to describe serch by sketch. This project’s aims are to guess what the user has drawn and search it on the web. This document will identify the software functinalities and give information about the requirements. However, the SRS document shows how to use the application.

### 3.1.2 Scope of Project

Sketch has always been an important tool for communication since the ancient times. Even nowadays everyone can communicate by sketch even if they don’t talk the same language. There are not enough programs that are efficient for sketch. The purpose of Search by Sketch project is to design an application that searches the sketches drawn by users on the web. For the project to be used by more audiences we have designed the application in android. [1]“Android gives developers a way to develop unique, creative applications and get those applications in the hands of customers.”.
In this project, there are 2 actors which are participant and admin. When the application runs participant can select to start drawing and then if the application fails to find a result or the result is incorrect participant can give an opinion on what the sketch is. When admin runs the application he/she has 3 options which are login, exit or check. The admin can login into the application to check whether the user entered opinions are true or false. Then admin and participant both have the option to exit the program.

### 3.1.3 Glossary

### Term Definition

Participant     The user who uses the application and draws a sketch
Database        Collection of images that we store to compare with the sketch
Android         An operating system that runs on mobile phones
Stakeholders    Any person who has contribution in the project

### 3.1.4 References

1.	Rick Rogers, John Lombardo, Zigurd Mednieks, and Blake Meike. 2009. Android Application Development: Programming with the Google SDK (1st ed.). O'Reilly Media, Inc..

3.1.5 Overview of the Document

The second part of the document describes functionalities of Search By Sketch. Requirements are described in Requirement Specification Chapter.
This chapter will explain the functionalities to software developers.The first part of this document is written for people which don’t know software development and the second part of this document is for software developers.

### 3.2.OVERALL DESCRIPTION

### 3.2.1 Product Perspective

Search by Sketch is an android application that aims to find best match for the sketch the user draws. This application will be suitable for all ages.

### 3.2.1.1 Development Methodology

We plan to use Scrum when developing this project. Scrum is agile development methodology developed by Ken Scwhaber. Its goal is to dramatically improve productivity in small teams. [1],[2] According to Coplien and Brooks works shows us small teams can work more effectively with Scrum.
In scrum the project is divided into sprints. All sprints must be equal length. Because of divided sprints it is easier to look back on your work and correct. Scrum has weekly meetings which take about 15 minutes so this helps on finishing the project in time. By looking at the facts Scrum is the most ideal methodology to use in this project.

### 3.2.2 User Characteristics

### 3.2.2.1. Participants

3.2.2.1.1       Participant must read and understand English Language because language of our application is English.

3.2.2.1.2       Participant must know how to use an android mobile phone.

3.2.2.1.3	Participant must be able to draw a sketch

### 3.2.2.2 Admin

3.2.2.2.1   Admin must read and understand English Language because language of our application is English.

3.2.2.2.2   Admin must know how to use an android mobile phone.

3.2.2.2.3   Admin must know how to develop software.

### 3. Requirements Specification

### 3.1.1 User Interfaces

The user interface will be work on Android.

### 3.1.2 Hardware Interfaces

The application requires an android mobile phone that must have a touchscreen. Also the application requires internet connection.

### 3.1.3 Software Interfaces

The application requires internet connection in order to be able to perform a search on the web.

### 3.1.4 Communications Interfaces

There are no external communications interface requirements.

### 3.2 Functional Requirements

### 3.2.1 Profile Management Use Case

### Use Case:

• Draw

• Login as Admin

• Exit

<img src="https://i.hizliresim.com/1GXm71.png" width="350" height="450">
 
Figure 1 Profile Management Use Case Diagram



### Brief Description:

In profile Management diagram (Figure 1) shows the basic operations where the participant and admin enter the system. Participant and Admin are able to use Exit funtion. Also participant can use the Draw function and Admin can use the Login As Admin funtion.

### Initial Step by Step Description:

1- Participant can Draw without logging in to the system.

2- Admin can login into system using username and passsword.

3- Participant and Admin can both use the Exit function to exit the system.

### 3.2.2 Draw Use Case

### Use Case:

• Draw a Sketch

• Clear Screen

• Give an opinion on Sketch

• Check Opinion

<img src="https://i.hizliresim.com/7y4EQr.png" width="350" height="450"> 

Figure 2 Draw Use Case Diagram


### Brief Description:

Figure 2 is a draw use case diagram.In this use case diagram participant enter draw a sketch mode, he/she can draw a sketch. If the participant wants to draw another sketch he/she will be able to clear the screen with clear screen option. If participant thinks the match is wrong or there are no mathes, he/she can give opinion about what the sketch is. Admin will check the opinions given by participants.



### Initial Step by Step Description:

1- If participant selects Draw a Sketch button, he/she can start to draw a sketch.

2- If participant selects Clear Screen button, screen will be cleared.

3- If participant selects Give an Opinion button, he/she will be able say what the sketch is.

4- If admin selects Check Opinion button, he/she will be able to decide if the opinion inputs from participants are true or false.

### 3.3 Performance Requirements

The android mobile phone must have the minimum requirements for the application to run:

1. Screen Size : 3.5” or bigger 

2. CPU: 1 Ghz Cortex-A9 or better 

3. RAM 512mb or better 

4. Touch screen

5. Internet Connection 

6. Operating System: Android 4.1.2 or better

### 3.4 Software System Attributes

### 3.4.1 Portability

Search by Sketch is designed for android mobile phones using Android Studio.The application can be adjusted to run on other mobile operating systems like IOS or Windows with basic adjustments.

### 3.4.2 Performance

The calculation time of Search by Sketch depends on the performance of the mobile phone and the quality of internet connection.

### 3.4.3 Usability

• For each sketch, the application will bring 7 results.

• When the application fails to find a result the participant can give an opinion.

### 3.4.4 Adaptability

Since no data is acquired and saved from the program there is no adaptability requirement.

### 3.4.5 Scalability

Since only one participant uses the system at a time, there is no scalability requirement.

### 3.5 Safety Requirement

You should not use Search by Sketch for long hours at a time. Looking at the screen for long hours can cause eye disorders. Search by Sketch should not be used while driving a vehicle or walking in the streets.

### 4.REFERENCES

[1]. J.O. Coplien, “A Generative Development-Process Pattern Language,” Pattern Languages of Program Design, J.O. Coplien and D.C. Schmidt, eds., Addison-Wesley, New York, 1995, pp. 184–237.

[2]. F.P. Brooks, The Mythical Man-Month: Essays on Software Engineering, Addison-Wesley, New York, 1995.
 
5.	Software Design Description

### 5.1.INTRODUCTION

### 5.1.1. PURPOSE

The purpose of this Software Design Document is providing the details of project titled as “Search by Sketch”.
The target audiance is people which want play a game or draw something. Spending free time is easier while using this program. We aim to guess what user has drawn and search it on web.
The purpose of Search by Sketch project is design an android application, which shall guess the sketch with using datasets and search it on web after that show 5 images to user. Search by Sketch program includes one mode which is draw. In draw mode, user can draw whatever she/he wants and the program should guess it correctly. After that, it should show images which is found on web. If program cannot understand the sketch, it should ask to user what the sketch is. The answer recieved by one of our admins to be approved.

### 5.1.2 Scope

This Document contains a complete description of the design of Search By Sketch on Android.
Android is an operating system developed by Google using Linux operating system and is used by millions of devices.Android is mostly used on phones and tablets. It is an operating system with low cost and open source code. Because Android is simple and easy to use we have choose Android.
Java is a programming language used widely for software development.Java is object oriented,class-based and concurrent.A Java code can run on all platforms that support java.Java gets most of its syntax from C/C++.

### 5.1.3 Glossary

BLOCK DIAGRAM     The type of schema which the components in the system are displayed in blocks.

ANDROID           An operating system that runs on mobile phones.

PARTICIPANT       The user who uses the application.

ADMIN             Admins which checks answers given by users.

### SDD Software Design Document

### 5.1.4 Overview of Document

Section is Use Case Realization. In this section, a block diagram of the system, which is designed according to use cases in SRS document, is displayed and explained.

### 5.1.5 Motivation

We are group of people which are senior students in computer engineering department in CANKAYA UNIVERSITY. We are interested in android programming. We aimed to combine our researches and android technology with leadership of our advisor. So in order to increase our knowledge in this field, we will learn Android Studio which is a program to make applications for Android operating systems.

### 5.2. ARCHITECTURE DESIGN

We plan to use Scrum when developing this project. Scrum is agile development methodology developed by Ken Scwhaber. Its goal is to dramatically improve productivity in small teams. [1],[2] According to Coplien and Brooks works shows us small teams can work more effectively with Scrum.
In scrum the project is divided into sprints. All sprints must be equal length. Because of divided sprints it is easier to look back on your work and correct. Scrum has weekly meetings which take about 15 minutes so this helps on finishing the project in time. By looking at the facts Scrum is the most ideal methodology to use in this project.

### 5.2.1 Architecture Design of Simulation

### 5.2.2.1 Profile Management

Summary: The System is used by Participant and Admin. Participant can draw and exit from the application. In addition to this the Admin can login into the system.

Actor: Participant, Admin

Precondition: User must download the application and run it.

### Basic Sequence:

1.	User must click button to start drawing.

2.	User must click the exit button to close the application.

3.	Admin can login into the system.

Exception: Database connection can be failed.

Post Condition: None

Priority: Low

### 5.2.2.2 Draw Menu

Summary: Participant can draw and clear a sketch, give an opinion on Sketch if program cannot recognise the sketch.Admin can check the opinion given by Paticipant.

Actor: Participant, Admin

Precondition: Participant must select draw button and Admin must be logged into the system.

### Basic Sequence:

1.	Participant can draw a sketch by selecting the draw button from draw menu.

2.	Participant can clear screen by selecting clear screen button from draw menu.

3.	Participant can give an opinion on sketch by selecting give and opinion on sketch button.

4.	Admin can check the opinion by selecting Check opinion button.

Exception: Server connection can be failed.

Post Condition: Admin might not approve the opinion given by the participant. If approved the opinion will be saved to database.

Priority: High

### 5.3.REFERENCES

[1]. J.O. Coplien, “A Generative Development-Process Pattern Language,” Pattern Languages of Program Design, J.O. Coplien and D.C. Schmidt, eds., Addison-Wesley, New York, 1995, pp. 184–237.

[2]. F.P. Brooks, The Mythical Man-Month: Essays on Software Engineering, Addison-Wesley, New York, 1995.







###  Conclusions

This document contains information about Search by Sketch. Our aim is just find the closest match for sketch Instead, we attempt to synthesize the functionality of the categorization and image search systems in order to provide both “closest match” image results as well as ranked guesses at the object portrayed in a query sketch.
We searched for similar work done before the project started like MindFinder. Researching about this project gave us a better perspective. After researching previous works, we have understood the requirements of the project.

### Acknowledgement

We are very grateful to Assist. Prof. Dr. Engin DEMİR for sharing his wisdom to us. Help of his is very helpful for searching about our project.
 
