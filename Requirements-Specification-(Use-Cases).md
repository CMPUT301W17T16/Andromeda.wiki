This is where we will store our user cases that we create for Project Part 2.
testing 6:31

Sample code taken from our TA’s project. It will look this screenshot when we post it to the wiki:

IMPORTANT NOTE: Their user cases had a different categories than the ones that Ken Wong expects.
------------------------------------------------Sample------------------------------------------------------------------
#Inventory
US 01.01.01
As a participant, I want to add a mood event to my mood history, each event with the current date and time, a required emotional state, optional trigger, and optional social situation.
##### Use Case 1 : User Adds Mood
|  Category | Description |   
|---|---|  
| **Participating Actors** | User | 
| **Goal** | Save a new mood history | 
| **Trigger** | User wants to add mood |
| **PreCondition** | Needs time and date, emotional state. Could have a trigger and a social situation|
| **PostCondition**| A new mood is added to the mood history |
| **Flow 1** | System Prompts User to enter Mood Information |
| **2** | User enters Time, Emotional State, Trigger (Optional), Situation (Optional) |
| **3** | System Creates the mood and displays its information to the user |
| **Exceptions** | |
| **1** | There is no date |
| **1.1** | System uses the current date |
| **2** | There is no Emotional State |
| **2.1** | System does note save, prompts user to enter a state |
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |
##### Test Cases
US 01.02.01
As a participant, I want the emotional states to include at least: anger, confusion, disgust, fear, happiness, sadness, shame, and surprise.
##### Use Case 2 : 
|  Category | Description |   
|---|---|  
| **Participating Actors** | User | 
| **Goal** | Express emotional state |
| **Trigger** | |
| **PreCondition** |  |
| **PostCondition**| Mood history now contains emotional state |
| **Flow** | |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |
##### Test Cases
US 01.03.01
As a participant, I want consistent emoticons and colors to depict and distinguish the emotional states in any view.
##### Use Case 3: Emoticon and Color for Emotional State
|  Category | Description |
|---|---|  
| **Participating Actors** | User |
| **Goal** | Have emoticon and screen color represent current emotional state | Think this goal is correct?
| **Trigger** | Creating a new mood event and choose an emotional state |
| **PreCondition** | Selected add new mood button |
| **PostCondition**| The mood event’s emoticon/screen color matches their chosen emotional state |
| **Flow** | 1. User selects add mood.<br> 2. System moves to new mood event screen.<br> 3. User chooses an emotional state.<br> 4. System draws the emoticon and changes the screen color based on what the user selected. |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |
##### Test Cases
US 01.04.01
As a participant, I want to view a given mood event and all its available details.
##### Use Case 4: 
|  Category | Description |   
|---|---|  
| **Participating Actors** | User |
| **Goal** |  |
| **Trigger** | |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** | |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |
##### Test Cases
US 01.05.01
As a participant, I want to edit the details of a given mood event of mine.
##### Use Case 5: 
|  Category | Description |   
|---|---|  
| **Participating Actors** | User |
| **Goal** |  |
| **Trigger** | |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** | |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |
##### Test Cases
US 01.06.01
As a participant, I want to delete a given mood event of mine.
##### Use Case 6: 
|  Category | Description |   
|---|---|  
| **Participating Actors** | User|
| **Goal** |  |
| **Trigger** | |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** | |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |
##### Test Cases
Other Details
US 02.01.01
As a participant, I want to express the reason why for a mood event using a brief textual explanation (no more than 20 characters or 3 words).
##### Use Case 7: Express Reason For Mood
|  Category | Description |   
|---|---|  
| **Participating Actors** | User |
| **Goal** | Give a short description for their mood |
| **Trigger** | |
| **PreCondition** | |
| **PostCondition**| A short explanation is g |
| **Flow** | |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |
##### Test Cases
US 02.02.01
As a participant, I want to express the reason why for a mood event using a photograph.
##### Use Case 7: Express Reason For Mood
|  Category | Description |   
|---|---|  
| **Participating Actors** | User |
| **Goal** | Add picture to  |
| **Trigger** | |
| **PreCondition** | Has a picture, has a mood |
| **PostCondition**| A short explanation is g |
| **Flow** | |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |
##### Test Cases
US 02.03.01
As a system administrator, I want the storage for each photographic image to be under 65536 bytes.
##### Use Case 6: 
|  Category | Description |   
|---|---|  
| **Participating Actors** | System |
| **Goal** |  |
| **Trigger** | |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** | |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |
##### Test Cases
US 02.04.01
As a participant, I want to specify the social situation for a mood event to be one of: alone, with one other person, with two to several people, or with a crowd.
##### Use Case 6: 
|  Category | Description |   
|---|---|  
| **Participating Actors** | User |
| **Goal** |  |
| **Trigger** | |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** | |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |
##### Test Cases
Profile
US 03.01.01
As a user, I want a profile with a unique username.
##### Use Case 6: 
|  Category | Description |   
|---|---|  
| **Participating Actors** | User|
| **Goal** | Ensure I have a unique username |
| **Trigger** | |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** | |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |
##### Test Cases

Mood History
US 04.01.01
As a participant, I want to view as a list my mood history, sorted by date and time, in reverse chronological order (most recent coming first).
##### Use Case 6: 
|  Category | Description |   
|---|---|  
| **Participating Actors** | User |
| **Goal** |  |
| **Trigger** | |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** | |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |
##### Test Cases
US 04.02.01
As a participant, I want to filter my mood history list to show only mood events that occurred in the most recent week.
##### Use Case 6: 
|  Category | Description |   
|---|---|  
| **Participating Actors** | User |
| **Goal** |  |
| **Trigger** | |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** | |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |
##### Test Cases
US 04.03.01
As a participant, I want to filter my mood history list to show only mood events with a particular emotional state. 
##### Use Case 6: 
|  Category | Description |   
|---|---|  
| **Participating Actors** | User |
| **Goal** |  |
| **Trigger** | |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** | |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |
##### Test Cases
US 04.04.01
As a participant, I want to filter my mood history list to show only mood events whose reason why text contains a given word.
##### Use Case 6: 
|  Category | Description |   
|---|---|  
| **Participating Actors** | User|
| **Goal** |  |
| **Trigger** | |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** | |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |
##### Test Cases

Mood Following and Sharing
US 05.01.01
As a participant, I want to ask another participant to follow their most recent mood event.
##### Use Case 6: 
|  Category | Description |   
|---|---|  
| **Participating Actors** | User|
| **Goal** |  |
| **Trigger** | |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** | |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |
##### Test Cases
US 05.02.01
As a participant, I want to grant another participant permission to follow my most recent mood event.
##### Use Case 6: 
|  Category | Description |   
|---|---|  
| **Participating Actors** | User|
| **Goal** |  |
| **Trigger** | |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** | |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |
##### Test Cases
US 05.03.01
As a participant, I want to view as a list the most recent mood events of the participants I am granted to follow, sorted by date and time, in reverse chronological order (most recent coming first).
##### Use Case 6: 
|  Category | Description |   
|---|---|  
| **Participating Actors** | User|
| **Goal** |  |
| **Trigger** | |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** | |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |
##### Test Cases
US 05.04.01
As a participant, I want to filter my mood following list to show only mood events that occurred in the most recent week.
##### Use Case 6: 
|  Category | Description |   
|---|---|  
| **Participating Actors** | User|
| **Goal** |  |
| **Trigger** | |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** | |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |
##### Test Cases
US 05.05.01
As a participant, I want to filter my mood following list to show only mood events with a particular emotional state.
##### Use Case 6: 
|  Category | Description |   
|---|---|  
| **Participating Actors** | User|
| **Goal** |  |
| **Trigger** | |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** | |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |
##### Test Cases
US 05.06.01
As a participant, I want to filter my mood following list to show only mood events whose reason why text contains a given word.
##### Use Case 6: 
|  Category | Description |   
|---|---|  
| **Participating Actors** | User|
| **Goal** |  |
| **Trigger** | |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** | |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |
##### Test Cases

Geolocation and Maps
US 06.01.01
As a participant, I want to optionally attach my current location to a mood event.
##### Use Case 6: 
|  Category | Description |   
|---|---|  
| **Participating Actors** | User|
| **Goal** |  |
| **Trigger** | |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** | |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |
##### Test Cases
US 06.02.01
As a participant, I want to see a map of the mood events (showing their emotional states) from my filtered mood history list (that have locations).
##### Use Case 6: 
|  Category | Description |   
|---|---|  
| **Participating Actors** | User|
| **Goal** |  |
| **Trigger** | |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** | |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |
##### Test Cases
US 06.03.01
As a participant, I want to see a map of the mood events (showing their emotional states and the username) from my filtered mood following list (that have locations).
US 06.04.01
##### Use Case 6: 
|  Category | Description |   
|---|---|  
| **Participating Actors** | User|
| **Goal** |  |
| **Trigger** | |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** | |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |
##### Test Cases
As a participant, I want to see a map of the most recent mood event of every participant (showing their emotional states) if the event has a location and is within 5 km of my current location.
##### Use Case 6: 
|  Category | Description |   
|---|---|  
| **Participating Actors** | User|
| **Goal** |  |
| **Trigger** | |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** | |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |
##### Test Cases

Offline Behavior
US 07.01.01
As a participant, I want to add, edit, or delete a mood event while offline, and have any of these changes synchronized once I get connectivity.
##### Use Case 6: 
|  Category | Description |   
|---|---|  
| **Participating Actors** | User|
| **Goal** |  |
| **Trigger** | |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** | |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |
##### Test Cases

