


##  TABLE OF CONTENTS
##      1.INTRODUCTION
##  	1.PURPOSE
## 	1.2 SCOPE
## 	1.3 GLOSSARY
## 	1.4 OVERVIEW OF DOCUMENT
##  	1.5 MOTIVATION
##  2.ARCHITECTURE DESIGN
##  	2.1 ARCHITECTURE DESIGN OF SIMULATION
##  2.2.1 PROFILE MANAGEMENT
##  2.2.2 DRAW MENU
   ## 3.REFERENCES



# 1.INTRODUCTION

# 1.1.	PURPOSE

The purpose of this Software Design Document is providing the details of project titled as “Search by Sketch”.

The target audiance is people which want play a game or draw something. Spending free time is easier while using this program. We aim to guess what user has drawn and search it on web.

The purpose of Search by Sketch project is design an android application, which shall guess the sketch with using datasets and search it on web after that show 5 images to user. Search by Sketch program includes one mode which is draw. In draw mode, user can draw whatever she/he wants and the program should guess it correctly. After that, it should show images which is found on web. If program cannot understand the sketch, it should ask to user what the sketch is. The answer recieved by one of our admins to be approved.

# 1.2 Scope

This Document contains a complete description of the design of Search By Sketch on Android.

Android is an operating system developed by Google using Linux operating system and is used by millions of devices.Android is mostly used on phones and tablets. It is an operating system with low cost and open source code. Because Android is simple and easy to use we have choose Android.

Java is a programming language used widely for software development.Java is object oriented,class-based and concurrent.A Java code can run on all platforms that support java.Java gets most of its syntax from C/C++. 

# 1.3 Glossary

 **BLOCK DIAGRAM** The type of schema which the components in the 
system are displayed in blocks

**ANDROID** An operating system that runs on mobile phones.

**PARTICIPANT** The user who uses the application

**ADMIN** Admins which checks answers given by users

**SDD** Software Design Document

# 1.4 Overview of Document

Section is Use Case Realization. In this section, a block diagram of the system, which is designed according to use cases in SRS document, is displayed and explained.
	

# 1.5 Motivation
		
We are group of people which are senior students in computer engineering department in CANKAYA UNIVERSITY. We are interested in android programming. We aimed to combine our researches and android technology with leadership of our advisor. So in order to increase our knowledge in this field, we will learn Android Studio which is a program to make applications for Android operating systems. 



# 2.ARCHITECTURE DESIGN

We plan to use Scrum when developing this project. Scrum is agile development methodology developed by Ken Scwhaber. Its goal is to dramatically improve productivity in small teams. [1],[2] According to Coplien and Brooks works shows us small teams can work more effectively with Scrum.

In scrum the project is divided into sprints. All sprints must be equal length. Because of divided sprints it is easier to look back on your work and correct. Scrum has weekly meetings which take about 15 minutes so this helps on finishing the project in time. By looking at the facts Scrum is the most ideal methodology to use in this project.

# 2.1 Architecture Design of Simulation

# 2.2.1 Profile Management

**Summary:** The System is used by Participant and Admin. Participant can draw and  exit from the application. In addition to this the Admin can login into the system.

**Actor:** Participant, Admin

**Precondition:** User must download the application and run it.

**Basic Sequence:**

1.	User must click button to start drawing.

2.	User must click the exit button to close the application.

3.	Admin can login into the system.

**Exception:** Database connection can be failed.

**Post Condition:** None

**Priority:** Low

# 2.2.2 Draw Menu

**Summary:** Participant can draw and clear a sketch, give an opinion on Sketch if program cannot recognise the sketch.Admin can check the opinion given by Paticipant.

**Actor:** Participant, Admin

**Precondition:** Participant must select draw button and Admin must be logged into the system

**Basic Sequence:**

1.	Participant can draw a sketch by selecting the draw button from draw menu.

2.	Participant can clear screen by selecting clear screen button from draw menu.

3.	Participant can give an opinion on sketch by selecting give and opinion on sketch button.

4.	Admin can check the opinion by selecting Check opinion button.

**Exception:** Server connection can be failed.

**Post Condition:** Admin might not approve the opinion given by the participant. If approved the opinion will be saved to database.

**Priority:** High




# 3.REFERENCES

[1]. J.O. Coplien, “A Generative Development-Process Pattern Language,” Pattern Languages of Program Design, J.O. Coplien and D.C. Schmidt, eds., Addison-Wesley, New York, 1995, pp. 184–237.

[2]. F.P. Brooks, The Mythical Man-Month: Essays on Software Engineering, Addison-Wesley, New York, 1995.




