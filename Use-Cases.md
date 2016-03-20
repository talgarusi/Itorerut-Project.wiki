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

![Diagram](http://www.interload.co.il/upload/3973621.jpg)

2.3 - Main formal use cases -

|Scenario Name| UC1. Filling Joining Application Form |
|---|---------|
|Main player|Volunteer.|
|Goal|Person who wants to join the movement.| 
|Scope and Level|Movement's website, Client.|
|Interested and interests|Volunteer - Want to join the movement, Human resources - Application form is submitted into the human resource data base.|                     
|Description|1. The candidate will enter the website and fill up a joining application form on-line. Than he will press send and the application will be submitted into the system.<br/>2. After the application was submitted, the system will send an automatic mail response to the candidate with the movement's details and its coming soon events.<br/>3. The system will send an update e-mail to the candidate letting him know his request is in progress.| 
|Trigger|The volunteer enter the joining page on movement website.|
|Prerequisite|The volunteer needs to fill the required fields in the joining form.|
|Conditions of Successful Finish|The system sends an email response to the candidate.| 
|Conditions of Failure Finish|The candidate's details will not be saved in the system.|
|Significant Scenario Success|The joining application form is submitted into the human resource application data base.|
|Extensions (Errors)|None.|
|Alternative Scenarios|None.|

|Scenario Name| UC2. VMS Volunteer |
|---|---------|
|Main player| Human Resource Manager |
|Goal|Create or update volunteer profile and assign him to a specific team. | 
|Scope and Level|VMS volunteer, Client|
|Interested and interests|Human resource manager - makes the process in a fast and simple way.|
|Trigger| An E-mail received to the human resource manager about a new person that want to volunteer. |
|Description|Create- The human resource manager will create a new volunteer profile in the system according to form details. <br/>He will Assign the volunteer to a specific team according to his requests.<br/>The system will send an automatic message to the team manager letting him know a new volunteer joined his team. <br/>The team manager will contact the new volunteer via an email (or the phone), welcoming him and giving him more details.<br/>Read-All entities permitted: relevant team manager, human resource, chairman CEO, CFO or Governing Council will be able to view all volunteer's details.<br/>Update- All entities permitted: relevant team manager, human resource, chairman CEO, CFO or Governing Council will be able to edit all volunteer's profiles. | 
|Prerequisite|Volunteer filling the joining form.|
|Conditions of Successful Finish|The volunteer profile is created and all relevant entities are updated.| 
|Conditions of Failure Finish|The profile not created.|
|Significant Scenario Success|1. The human resource manager create a new profile.<br/>2. The human resource manager replaced a team to a volunteer.<br/>3. The human resource manager read the volunteer profile.|
|Extensions (Errors)|None.|
|Alternative Scenarios|None.|