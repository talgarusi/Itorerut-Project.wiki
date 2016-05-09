##Iteration goals:

|Goal|Details|
|----|---------|
|New WP website|In order to make "itorerut" movement for accessible and friendly we will deploy new one page design website which will be optimize for mobile devices.|
|Filling Joining Application Form on the movement website|In order to join "itorerut" movement one needs to fill an online form which is found on the movement's website. This form is sent automatically to human resource management to be handled.|
|Create members page in the web application|Creating members page which display all the movement members in one table|
|Add\Remove\Edit members|We will implement removing and adding an member(volunteer) from the Data base|

##Planned points:
Points rates are between 1-10

VMS web application :
- Deploy web application at AZURE - 1 point.44
- Create the server side with Nodejs and express - 4 points.
- Create routes between pages - 5 point.
- Build the main members page - 4 point.
- Add\Delete\Edit members functionality to the members page - 7 points.
- Create the DB side with MongoDB - 8 points.

Itorerut WP site:
- Select Design to the website (we all agree on parallax scrolling) - 2 points.
- Build the structure of the WP site - 5 points.
- Create the joining form on the website - 3 points.
- Start to insert date according to customer request - 5 points.

Total : 44 points.

##Team members for this iteration:
1.Ofir Nagadi:
               
               - Select Design to the website

               - Build the structure of the WP site

               - Create the joining form on the website

               - Start to insert date according to customer request

2.Shon Otmazgin:
               
               - Deploy web application at AZURE

               - Create the server side with Nodejs and express

               - Create routes between pages

               - Build the main members page 

               - Add\Delete\Edit members functionality to the members page

               - Create the DB side with MongoDB


###Implementation Step:
| #        |           Title                       | Estimate Time (hours)|
|----------|---------------------------------------|------------------|
|    1     |select WP design|3| 
|    2     |build the WP structure|45|
|    3     |Create the joining form|5| 
|    4     |adding data to the website|45| 
|    5     |deploy a web application at AZURE|1| 
|    6     |create the server side|10|
|    7     |Create routes between pages|6| 
|    8     |Build the main members page|9| 
|    9     |Add\Delete\Edit members functionality to the members page|9| 
|    10    |Create the DB side with MongoDB|10| 

##Iteration Result:

###[Link to deployment](http://vms-project1.azurewebsites.net/)

####Members table
![](https://github.com/talgarusi/Itorerut-Project/blob/master/images/Iteretion%201%20images/pic1.png?raw=true)

####Add new members 
![](https://github.com/talgarusi/Itorerut-Project/blob/master/images/Iteretion%201%20images/pic2.png?raw=true)

####Edit\delete members 
![](https://github.com/talgarusi/Itorerut-Project/blob/master/images/Iteretion%201%20images/pic3.png?raw=true)

####Joining form
![](https://github.com/talgarusi/Itorerut-Project/blob/master/images/Iteretion%201%20images/pic4.png?raw=true)

####[The WP website](http://wake.ofirnagadi.com/)
![](https://github.com/talgarusi/Itorerut-Project/blob/master/images/Iteretion%201%20images/pic5.png?raw=true)

##Task status:

[Task Table](https://github.com/talgarusi/Itorerut-Project/milestones/iteration%201%20-%20MVP)

[Missions tracking on huboard](https://huboard.com/talgarusi/Itorerut-Project/)

![](https://github.com/talgarusi/Itorerut-Project/blob/master/images/Iteretion%201%20images/huboard.png?raw=true)

##Accomplished points:
Points rates are between 1-10

VMS web application :
- Deploy web application at AZURE - 1 point.44 - **DONE**
- Create the server side with Nodejs and express - 4 points. - **DONE**
- Create route between pages - 5 point. - **DONE**
- Build the main members page - 4 point. - **DONE**
- Add\Delete\Edit members functionality to the members page - 7 points. - **DONE**
- Create the DB side with MongoDB - 8 points. - **NOT DONE data on localstorage for this iteration** 

Itorerut WP site:
- Select Design to the website (we all agree on parallax scrolling) - 2 points. - **DONE**
- Build the structure of the WP site - 5 points. - **DONE**
- Create the joining form on the website - 3 points. - **DONE**
- Start to insert date according to customer request - 5 points. - **DONE**

Total: 36 points.

##Testing
- Deploy web application at AZURE - **verified with AZURE interface**
- Create the server side with Nodejs and express - **checking all node modules installed (npm)**
- Create route between pages -  
**verified routes of the server on 
localhost:3000, localhost:3000\todos, localhost:3000\contacts, localhost:3000\contact\:id 
also same tests on AZURE***
- Build the main members page - **verified see [table](http://vms-project1.azurewebsites.net/contacts)**
- Add\Delete\Edit members functionality to the members page - **functionality verified, Add\Delete\Edit members tested and was verified on localhost chace for now**

- Build the structure of the WP site - **verified with client**
- Create the joining form on the website - 
**few test forms were filled and all details were received in the email hr@in-jerusalem.org**
- Start to insert date according to customer request - **data inserted**

##Team Meetings
Start-Iteration Meeting
- Planned points for this iteration.
- Split tasks between team members.
- Build the wiki iteration structure.

End-Iteration Meeting
- View iteration result.
- Testing the iteration result and open issues on bugs.
- Re-write the iteration result wiki

##Client feedback:
1. Add the option for filter the table.
2. the colors of the WP website.
3. was very excited from the result.

##Code reviews
- Commit: [added iteration 1 images](https://github.com/talgarusi/Itorerut-Project/commit/1223b47a06204d49dfa725e8bbfd1ac058566561#commitcomment-17396805)


##Iteration Conclusion
- The MVP of our application done with success.
- All the planned features were accomplished except the MongoDB integretion.
- In the next iterations we will stay around the 25-30 points - its more reliable and efficient. 