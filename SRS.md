###Volunteer Managment Software(VMS) - Software Requirements Specification
  
##1. Introduction
1.1 - Goal -

 * The product: "VMS" - The product that will organize the volunteer management.

 * The development environment - The product will serve the human resource department in Itorerut movement.

 * The product will improve the unorganized volunteer management process.

 * The product won't organize the schedule itself, but will help the team manager place the fit volunteer on the fit team as he wish consider on the volunteer's constrains.

 * The main advantages of "VMS" are: simple interface, availability, saves time.

 * Our client: The human resource department in Itorerut movement and the teams managers of the different groups in the movement.

1.2 - Scope - 

The product is an opportunity to simply the volunteering management process that the team manager does manually most of the time.<br/> The idea is to help him to do it with his own judgment while giving feedback on his decisions. <br/> The system won't make the manage.
The product will use MEAN stack properties.  
Security and information availability will be principles in this product

1.3 - Terms -

<u>"VMS"</u> - Volunteer management system.

<u>"MEAN-STACK"</u> - platform using MongoDB, Express.js, Anguler, Node.js.

<u>"WP"</u> - Wordpress platform .

1.4 - Review -  

The rest of this document will discuss the possible using cases that the product might face, the "users stories" that demonstrate them using the system and that way we'll be able to figure future problems and solve them in advance.
The document also focus on the products requirements.       

##2. Use Cases
     
 * [_**User Cases**_](https://github.com/talgarusi/Itorerut-Project/wiki/Use-Cases)             

##3. User Stories


| US# | Story | Description |
|---|---------|-------------|
| US1 | Filling Joining Application Form. | In order to join "itorerut" movement one needs to fill an online form which is found on the movement's website. This form is sent automatically to human resource management to be handled. |
| US2 | VMS Volunteer. | The system will be able to create/ read/ update volunteers.<br/>The data base will save the following fields:<br/>1) Email.<br/>2) First-Name.<br/>3) Last-Name.<br/>4) Phone-Numbers.<br/>5) Address -Neighborhood<br/>6) Age.<br/>7) Birthday.<br/>8) Anniversary day.<br/>9) Relationship status.<br/>10) Qualifications.<br/>11) Join-Date.<br/>12) Comments.<br/>13) Participate in teams.<br/>14) Status.<br/>16) Role<br/>Permissions: Human Resource Management. |
| US3 | Alert Team Leaders to Update Volunteers details. | In order to maintain volunteers history and to enable drawing conclusions by statistical reports for example, the system will alert the team manager to update the volunteers details. |
| US4 | Alert for shortage of volunteers. | As a part of the continuous and proper activity of movement and its management and  resource planning , In order to abstain shortage in volunteers,  the  system will alert management  and resource planning team when the number of volunteers  will reach a  predetermined point. |
| US5 | VMS Events | The system will be able to create / read / update / delete events<br/>Fields:<br/>1) Location.<br/>2) time.<br/>3) Participants.<br/>4) Details.<br/>5) Event Creator.<br/>Permissions: Every volunteer in the movement is permitted to create / read / update / delete events. |
| US6 | Volunteer Calendar. | The system will have a calendar that will contain all the movement's activities.<br/>There will be events that built in the calendar (such as: movement events, team meeting) the only people who may change the major events will be those with the permissions.<br/>All the volunteers could see the calendar and will be able to update it for their own purposes, but they cannot overwrite a major event.<br/>In terms of permissions the "stability" of the events will be set by the user rank. E.g. The team manager will set the team meeting and the volunteer won't be able to re-schedule it or re-write it. |
| US7 | VMS Tasks. | The system will be able to create/ read/ update/ delete tasks.<br/>Fields:<br/>1) Project.<br/>2) Details.<br/>3) Due date.<br/>4) Assigning person.<br/>5) Priority.<br/>6) done?<br/><br/>Every volunteer has a task list which includes sub lists, one for each project he participates.<br/>Permissions: Every volunteer has a task list which includes sub lists, one for each project he participates.<br/>Every volunteer is permitted to add/ read/update/create tasks. The volunteer's manager is also permitted to add for his subjects. |
| US8 | Tasks presentation. | The system will present all task lists belong to a specific volunteer.<br/>The system will also permit team managers to view their team member's task list. |

##4. Environmental requirements
4.1 - Hardware requirements: 

The software requires a computer and an Internet connection works and also a server.

4.2 - Software requirements: 

The software will use MEAN stack properties and functionality. 

4.3 - User interface - Prototype: 

Volunteers list:

![](https://github.com/talgarusi/Itorerut-Project/blob/master/images/prototype-pic1.PNG?raw=true)

Adding new volunteer:

![](https://github.com/talgarusi/Itorerut-Project/blob/master/images/prototype-pic2.PNG?raw=true)