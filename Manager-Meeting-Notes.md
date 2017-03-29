-Meeting 1 Feb 14, 2017
* Recommend using draw.io from google drives to edit/make the storyboard. It's good because multiple people can edit it at the same time.
* Step 3/4 require step 1 (use cases) to be finished.
* We can edit our user cases on google doc's.

-Meeting 2 Feb 28, 2017

Attendance: Jeff, Bowen, Brett, Livia
* Focus on: Notification, MainPage, LoginActivity, ViewMood, UserInfo. Leave the others for project 5
* For classes: User, UserMode1, ElasticSearch and Mood and need both controllers.
* We should each do one activity
* Login and Notifications are the easier ones so they should do both controllers 
* Need to make intent test (UI lab 7)
* Feedback: address anything that Conner said in the email this is actually for marks. Implement anything that he suggests. 
* Colour coding helps identify what goes where and what each object is
* In the UML class diagram we should specify what kind of relationships they have with each other (one to one)
* In the MoodController - "How does it relate to the mood? How many moods will it have" include the properties.
* MVC - Model view controller; 
* A model is the thing you are storing data in. (Mood), a view is something you see (ViewMood)
* Everybody that looked at the Mood will be notified to reupdate themselves through ViewMood
* All of the observers of Mood need to be notified when Mood changes. That's the concept of MVC
* Observers (Mood) and Observable (ViewMood)
* Try to meet outside of class
* Prototype should be functioning, try the bigger things early.
* Have to meet the user stories, the use cases help you understand what they user stories mean. Fulfill the requirements from the client.
* Suggested order: Make the UI screens (login, mainpage) try to make them pretty
* Wow factor from another group: stats on moods, think about it sooner than later, you can draw a circle on the map (kind of like over lapping venn diagram, like all of your anger moods are in a certain range), maybe an inbox that you can message other people. 
* Remove the password, it's not necessary. If we ever decide to use passwords, DO NOT use your own library.
* Any updates that we do (removing the password) we have to update the user interface and story board. 
* If the use cases are ambiguous ask for clarification. 

###**YOU MUST DEMO FOR THE CLASS**`



-Meeting 3 March 7, 2017

Attendance: Jeff, Bowen, Brett, Livia, Steen
* Half way prototype: Half the use **cases** are done
* We should lock down master and do pull requests on them, so we don't have merge conflicts?
* Be aware of which pull request we do, there are different strategies and it may not be what we want
* You can read up on ShawOne? collisions if you have the time to do so.
* We can change the use cases if we feel that it's not reasonable to finish it in the time
* WOW factor: either a chat or function to comment on someone's mood **It does need to be in the release planning** we can also have multiple WOW factors but it has to be up to par with other groups. 
 

Things to do before we meet on Sunday:
* Address the feedback from project 2 and project 3
* Update the UML (Individually)
* Update the storyboard (Bowen)
* Copyrights on our code
* Javadocs on your code
* Updating all test case to test the functionality on all classes completely
* Check off the use cases. 


-Meeting 4 March 14, 2017

Attendance: Bowen, Brett, Livia, Steen

* Next time you demo populate the app with data
* Add use case for our WOW factor: Comments
* For filter you might not be able to filter locally. If you use ES and the user is offline you have to let the user know why they can't filter. 

Parts that we want to work on for project 5:
* Steen: ElasticSearch, Offline, filters
  * US 07.01.01, US 04.04.01 / US 05.06.01, US 04.03.01 / US 05.05.01, US 04.02.01 / US 05.04.01
* Brett: Notifications
  * US 05.01.01 / US 05.02.01
* Bowen: Maps
  * US 06.02.01, US 06.03.01, US 06.04.01
* Livia: Picture, emotion/color
  *  US 01.03.01, US 02.02.01, US 02.03.01
* Jeff: Comments? 

Things to do:
* Do the feedback
* Update UML
* Change the appearance of the app
* Cite all of the websites that you use

-Meeting 4 March 21, 2017
Attendance: Brett, Livia, Steen, Jeff

* UserTest needs to be addressed
* Unit test needs more variety, still lacking.
* OSM is easier than google maps (Was demoed in lab 8)
* 

-Meeting 5 March 28, 2017
Attendance: Brett, Livia, Bowen, Jeff

* Need documentation up to date and a video demo
* Look at both project part 5 and the marking rubric 
* Make the WOW factor impressive; if two groups both have comments people are going to compare
* Change the color of the comment if a certain keyword is used. 
* Don't make your app look awful; spend time making it look decent
* **All of us have to attend**
* 10 minutes to do the demo and some time for question.
* * Show off all the features and have all of the data; populated into the app
* * Have to be aware that it can go quickly; announce what you are going to do then do it
* * Repeating what you are doing helps fill the quiet classroom, practice/time doing your demo.
* * Doing the presentation on the projector, make sure we have the appropriate cords
* Video demo must be separate
* * Kinda like a kickstarter; pitch your idea
* * Talk - there should be audio
* * 5 minutes
