#**SDS - Software Design Specifications:**

##Introduction
* According to the [Use Cases](https://github.com/talgarusi/Itorerut-Project/wiki/Use-Cases) and the Users Stories described on the [SRS](https://github.com/talgarusi/Itorerut-Project/wiki/SRS) page, we'll build a guideline scheme for our project.

* On this page we'll describe the structure of the project, the classes and the "basic" pages of the system.

* On the class diagram we'll describe the classes and the connection between them. 

##Targets

a. Create a unified map software and preparation for the realization of our software.

b. Create a unified image as much as possible which help us to split the tasks of the implementation between team members.

c. Give customers more professional image and high perspective about the product.

d. Limit the product.

e. Checking correctness of software design.

##Capabilities

| Capability | Risk Level if not implemented | Capability description |
|------------------|------|-------------------------------------------------------------|
|Log in|Critical|The volunteer member has to log in to the system in order to watch the current events/tasks of his team and movment and to add new events/tasks. The Human Resource Manager has to log in to the system in order to edit, add/remove volunteers.|
|Edit/Add/Remove volunteers|Critical|The Human Resource need the ability to add new volunteer, remove and edit exist volunteer's profile which make the system update.|
|Edit/Add/Remove events/tasks|Medium|The volunteer need the ability to add new events/tasks, remove and edit.|
|Movment calender|Low|The system should have a calendar that will contain all the movement's activities.|
|Managing the events/tasks and the volunteers easily|Critical|The team manager need to manage his team according to the team's events/tasks - That's one of the main goals of the VMS.|

###[Deployment Diagram](https://github.com/talgarusi/Itorerut-Project/wiki/Deployment-Diagram)
Description of the hardware, devices and services that connect to the project system.

###[Class Diagram & CRC Cards](https://github.com/talgarusi/Itorerut-Project/wiki/Class-Diagram-&-CRC-Cards)
Description of the system "players" and classes as cards that describe the responsibilities and collaborates of each one of those. 

###[Sequence Diagram](https://github.com/talgarusi/Itorerut-Project/wiki/Sequence-Diagram)
Description of interaction between two parts of the system that demonstrate one of the system operations.

##[Persistence](https://github.com/talgarusi/Itorerut-Project/wiki/Persistence)
Description of the system database.

##Non Functional Requests
(<b>Requirement:</b> Solution)</br>

* <b>Easy to use:</b> Simple interface that can be figured out quickly.</br>
* <b>Backup:</b> Save the previous and the current volunteers, tasks and events data.</br>
* <b>Flexibility:</b> The product can be change in order to serve different places with different kinds of organizations.</br>
* <b>Compatibility:</b> Can be used on all kinds of browsers.</br>
* <b>Extensibility:</b> Can be improved depending on feedback.</br>
* <b>Privacy:</b> In order to access the system the user should insert his personal Username and Password. The goal of this action is to give different ranks different permissions to the system and that the manager can know which user did each transaction. The authorizations for each user will be given by the system administer.</br>
* <b>Allow access to multiple users:</b> More than one user could access the system at the same time.</br>
* <b>Technical Support:</b> The company providing the system will support the system 24/7. If need arises, on-field technical support/guidance will be given.</br>


##Risks Management
|Risk|Level of effect|Probability|Avoidance|Alternative option|
|-----|----------------|-----------|------------|--------------------|
|The customer doesn't figure how to use the system|High risk|Possible|Simple interface and instruction manuals|-|
|Lack of cooperation from the volunteers and human resources|High risk|High|The product is new, so in order to make it desirable, the interface we'll be simple, convenient and inviting|-| 
|Unstable web service|Low risk|Possible|Software testing and exceptions handling|-|
|Lack of time for complete|High risk|High|Split the work between the members|In case of lack of time, decide together what things are more important to finish and take care about those things first|-|
|Complicated database design|High risk|Low|discussing and build the database design together in order to find possible issues before we get lost|Using similar databases of similar projects as example and design a better database|  

##[User Manual](https://github.com/talgarusi/Itorerut-Project/wiki/User-Manual)