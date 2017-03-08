-Meeting 1 Feb 14, 2017
Recommend using draw.io from google drives to edit/make the storyboard. It's good because multiple people can edit it at the same time.

Step 3/4 require step 1 (use cases) to be finished.

We can edit our user cases on google doc's.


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
> Addressing Feedback: G(-0.5)
> - I'll try to make it more clear when I'm giving you a suggestion and when you are required to make a change from >now on
> 
> OOAD: E(3)
> - I have no other comments other than keep your documents up to date as they may need to change in the future
> 
> Unit Testing: S(0)
> - I had to fix one of your tests, it wasn't running because it couldn't resolve the variable to anything (moodTest testGetters)
> - Pleas fix all of the following for next time:
>  + testEmotion() doesn't seem to be testing anything to me, you set an emotion and then check if the colors are the same. Don't get me wrong, its ok that it's failing but in the future will setting an emotion also set the color?
>   + the MoodControllerTest is failing for a bad reason, "java.lang.IndexOutOfBoundsException". If you're trying to get that exception then you should try-catch it, how ever you test shouldn't fail because of it.
>   + NotificatoinsTest testGetters, what is it testing? There atleast needs to be an assert statement.
> - All and all, you simply need more tests to get coverage of the functionality


