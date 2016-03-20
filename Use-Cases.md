2.1 - Table of actors and their goals -

|Actor name|Description|
|---|---------|
|Management|One of the next roles: Chairman, CEO, CFO or Governing Council. All roles in charge of the movement's strategy and operation decisions.|
|Human Resource Manager|The management process of the movement's volunteering force, or human resources. It is responsible for the attraction, selection, and rewarding of volunteers, while also overseeing movement's leadership and culture. Also in charge of managing the public applications filed.| 
|Team Manager|The head of one of the 15 teams existing in the movement. The team manager is in charge of projects regarding to his team field and also managing the team's routine activities.|
|Volunteer|All characters in the movement are volunteering, from the junior volunteers only active on one of the teams to the chairman which also can be active in one of the teams.|
|Applier|Every resident of Jerusalem or outside of it, which sees fit to apply for help, report a hazard or anything improper in the city Jerusalem.|

*The organization that work with us currently is Itorerut movement. 

2.2 - Use Case Diagram - 

![Diagram](http://s6.postimg.org/wclmiglgh/UML1.png)

2.3 - Main formal use cases -

|Scenario Name| UC1. Filling Joining Application Form |
|---|---------|
|Main player|Volunteer|
|Goal|Person who wants to join the movement.| 
|Scope and Level|Volunteer and movement website.|
|Interested and interests|Volunteer - Want to join the movement , Human resources - Application form is submitted into the human resource data base.|                     
|Description|1. The candidate will enter the website and fill up a joining application form on-line. Than he will press send and the application will be submitted into the system.<br/>2. After the application was submitted, the system will send an automatic mail response to the candidate with the movement's details and its coming soon events.<br/>3. The system will send an update e-mail to the candidate letting him know his request is in progress.| 
|Trigger|The volunteer enter the joining page on movement website |
|Prerequisite|The volunteer needs to fill the required fields in the joining form.|
|Conditions of Successful Finish|The system sends an email response to the candidate.| 
|Conditions of Failure Finish|The candidate's details will not saved in the system.|
|Significant Scenario Success|The joining application form is submitted into the human resource application data base.|
|Extensions (Errors)|None.|
|Alternative Scenarios|None.|


|Scenario Name| UC2. Organize Shifts Schedule|
|---|---------|
|Main player|"Shifts manager"|
|Goal|Make schedule consider on the employees constrains| 
|Scope and Level|Shifts schedule, main client|
|Interested and interests|Shifts manager - make the schedule in a fast and simple way|
|Description|Shifts manager on his home page can see the next 2 weeks schedule table, on each shift cell there will be the names of the crew members that assigned to the specific shift. Click on the shift cell will take the manager to the shift page, there will be a list of the employees and their names will be painted according to their constrains, according to that, the manager will assign the right employees in the way he decide| 
|Trigger| The shift manager would like to make the schedule as fast as possible and make the employees as satisfied as possible|
|Prerequisite|Employee loged in to the system|
|Conditions of Successful Finish|Shifts manager succeed to take into account most of the employees constraints| 
|Conditions of Failure Finish|Shifts manager fails to take into account most of the employees constraints|
|Significant Scenario Success|1. Shifts manager log in with a username and password.|
||2. Shifts manager reaches the Bi-weekly shift schedule of the current and next week.|
||3. Shifts manager can add a new employee that was hired, or by pressing on a slot, he will get to a new page where he can organize the day shifts considering employees constraints.|
||4. Shifts manager can save Bi-weekly shift schedule without sending it to the employees and he can send the organized schedule for the next 2 weeks after the deadline of employees submition is over, that the Employees will see it. |
|Extensions (Errors)||
|Alternative Scenarios||