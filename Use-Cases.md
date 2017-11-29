
## [Habits](#habits-1)
* [UC 01.01 Add New Habit](#uc-0101-add-new-habit)
* [UC 01.02 View A Habit](#uc-0102-view-a-habit)
* [UC 01.03 Edit A Habit](#uc-0103-edit-a-habit)
* [UC 01.04 Delete A Habit](#uc-0104-delete-a-habit)
* [UC 01.05 ToDoList For Today](#uc-0105-todolist-for-today)
* [UC 01.06 View My Habits List](#uc-0106-view-my-habits-list)

## [Habit Events](#habit-events-1)
* [UC 2.01 Add New Habit Event](#uc-201-add-habit-event)
* [UC 2.02 View Habit Event](#uc-202-view-habit-event)
* [UC 2.03 Edit Habit Event](#uc-203-edit-habit-event)
* [UC 2.04 Delete Habit Event](#uc-204-delete-habit-event)
* [UC 2.05 Change Photo Size Constraint](#uc-205-change-photo-size-constraint)

## [Profile](#profile-1)
* [UC 03.01.01 User Profile](#uc-030101-user-profile)

## [Habit History](#habit-history-1)
* [UC 04.01.01 View my habit history](#uc-040101-view-my-habit-history)
* [UC 04.02.01 Filter my habit history list](#uc-040201-filter-my-habit-history-list)
* [UC 04.03.01 Search for habit event](#uc-040301-search-for-habit-event)

## [Habit Following and Sharing](#habit-following-and-sharing-1)
* [UC 05.01.01 Request to Follow](#uc-050101-request-to-follow)
* [UC 05.02.01 Grant Permission to Follow](#uc-050201-grant-permission-to-follow)
* [UC 05.03.01 Following Status ](#uc-050301-following-status)


## [Geolocation and Maps](#geolocation-and-maps-1)
* [UC 06.01.01 Attach Location](#uc-060101-attach-location)
* [UC 06.02.01 Show Event on Map](#uc-060101-show-event-on-map)
* [UC 06.04.01 Highlight Event](#uc-060401-highlight-event)

## [Offline Behaviour](#offline-behaviour-1)
* [UC 07.01 Offline Behaviour: Add/Edit Habit](#uc-0701-offline-behaviour-addedit-habit)
* [UC 07.02 Offline Behavior: Add/Edit Habit Event](#uc-0702-offline-behaviour-addedit-habit-event)

## [Wow Factor](#wow-factor-1)
* [UC 08.01 Comment on My Habit](#uc-0801-comment-on-my-habit)
* [UC 08.02 Comment on Another User's Habit](#uc-0802-comment-on-another-users-habit)
* [UC 08.03 Kudos on My Habit](#uc-0803-kudos-on-my-habit)
* [UC 08.04 Kudos on Another User's Habit](#uc-0804-kudos-on-another-users-habit)

## Habits
| Item | Description |
| --- | --- |
| Use Case Name | Content Cell |
| Participating Actors | Content Cell |
| Goal | Content Cell |
| Trigger | Content Cell |
| Precondition | Content Cell |
| Postcondition | Content Cell |
| Basic Flow | Content Cell |
| Exceptions | Content Cell |
| Related User Stories | Content Cell |

### UC 01.01 Add New Habit
| Item | Description |
| --- | --- |
| Use Case Name | Add New Habit |
| Participating Actors | Participant |
| Goal | Participant adds a new type of habit |
| Trigger | Participant clicks the add new habit button |
| Precondition | Participant wants to add a new type of habit |
| Postcondition | On success, a new type of habit added to database and My Habits List |
| Basic Flow | 1. Participant clicks “+” Button in MY HABITS page. <br/>2. System shows a new page that prompts the participant to enter the title, reason, date to start and plan of this new type of habit. <br/>3. Participant enters the title of the habit. <br/>4. Participant enters the reason of the habit. <br/>5. Participant click the date pull down menu. <br/>6. System lists future dates, prompting for a selection. <br/>7. Participant browses and selects a date to start this habit. <br/>8. System shows the selected date for this habit to start. <br/>9. Participant chooses the days of the week that this habit should occur. <br/>10. Participant clicks the save button. <br/>11. System saves this new habit, goes back to MY HABITS page, and shows the newly created habit at the end of my habits list. |
| Exceptions | 3. The habit title has more than 20 character. <br/>3.1 System displays an error and prompts Participant to enter the title with no more than 20 characters. <br/>3.2 System waits in Create Habit Page until Participant enters the title with no more than 20 characters. <br/>3.3 Participant clicks the Cancel button to cancel the creation of this new habit. <br/>3.4 System goes back to MY HABITS page and shows the list of Participant's old habits. <br/>4. The habit reason has more than 30 character. <br/>4.1 System displays an error and prompts Participant to enter the reason with no more than 30 characters. <br/>4.2 System waits in Create Habit Page until Participant enters the reason with no <br/>more than 30 characters. <br/>4.3 Participant clicks the Cancel button to cancel the creation of this new habit. <br/>4.4 System goes back to MY HABITS page and shows the list of Participant's old habits. <br/>5. Participant did not select a date to start. <br/>5.1 System uses the date that this new habit created and proceeds. |
| Related User Stories | <ul><li> US 01.01.01: As a participant, I want to add a new type of habit, giving it a brief title, reason, and date to start. <br/></li><li> US 01.02.01: As a participant, I want a habit to have a plan for what days of the week it should regularly occur. <br/></li><li> US 01.06.01: As a participant, I want a habit title to be no more than 20 characters and habit reason to be no more than 30 characters.</li></ul> |

### UC 01.02 View A Habit
| Item | Description |
| --- | --- |
| Use Case Name | View A Habit |
| Participating Actors | Participant |
| Goal | Participant views the details of the selected habit |
| Trigger | Participant clicks a habit item in the MY HABITS list |
| Precondition | Participant wants to view the details of the selected habit |
| Postcondition | On success, the details of the selected habit displayed |
| Basic Flow | 1. Participant clicks a habit item in MY HABITS page. <br/>2. System displays the details of the selected habit (i.e. The habit title, the habit reason, the start date of the habit, the plan of the habit)|
| Exceptions | <br/> |
| Related User Stories | <ul><li> US 01.03.01: As a participant, I want to view a given habit and its details.</li></ul> |

### UC 01.03 Edit A Habit
| Item | Description |
| --- | --- |
| Use Case Name | Edit A Habit |
| Participating Actors | Participant |
| Goal | Participant edits the details of the selected habit |
| Trigger | Participant clicks a habit item in the MY HABITS list |
| Precondition | Participant wants to edit the details of the selected habit |
| Postcondition | On success, the changes made for the selected habit saved in database and My Habits List |
| Basic Flow | 1. Participant clicks a habit item in MY HABITS page. <br/>2. System displays the details of the selected habit (i.e. The habit title, the habit reason, the start date of the habit, the plan of the habit) <br/>3. Participant edits the title of the habit. <br/>4. Participant edits the reason of the habit. <br/>5. Participant clicks the date pull down menu. <br/>6. System lists future dates, prompting for a selection. <br/>7. Participant browses and selects a new date to start this habit. <br/>8. System shows the selected date for this habit to start. <br/>9. Participant re-chooses the days of the week that this habit should occur. <br/>10. Participant clicks the save button. <br/>11. System saves the changes made for the selected habit, goes back to MY HABITS page, and updates the selected habit in MY HABITS list. |
| Exceptions | 3. The habit title has more than 20 character. <br/>3.1 System displays an error and prompts Participant to enter the title with no more than 20 characters. <br/>3.2 System waits in Create Habit Page until Participant enters the title with no more than 20 characters. <br/>3.3 Participant clicks the Cancel button to cancel the edition of the selected habit. <br/>3.4 System goes back to MY HABITS page and shows the list of Participant's old habits. <br/>4. The habit reason has more than 30 character. <br/>4.1 System displays an error and prompts Participant to enter the reason with no more than 30 characters. <br/>4.2 System waits in Create Habit Page until Participant enters the reason with no more than 30 characters. <br/>4.3 Participant clicks the Cancel button to cancel the edition of the selected habit. <br/>4.4 System goes back to MY HABITS page and shows the list of Participant's old habits. |
| Related User Stories | <ul><li> US 01.04.01: As a participant, I want to edit the details of a habit of mine.</li></ul> |

### UC 01.04 Delete A Habit
| Item | Description |
| --- | --- |
| Use Case Name | Delete A Habit |
| Participating Actors | Participant |
| Goal | Participant deletes the selected habit |
| Trigger | Participant slide left the on the screen on the MY HABITS list |
| Precondition | Participant wants to delete a habit |
| Postcondition | On success, the selected habit deleted |
| Basic Flow | 1. Participant slide left the on the screen on the MY HABITS list. <br/>2. System deletes the selected habit item from MY HABITS list and database. |
| Exceptions | <br/> |
| Related User Stories | <ul><li> US 01.05.01: As a participant, I want to delete a habit of mine.</li></ul> |

### UC 01.05 ToDoList For Today
| Item | Description |
| --- | --- |
| Use Case Name | ToDoList For Today |
| Participating Actors | Participant |
| Goal | Participant views a list of habits needs to do today |
| Trigger | Participant clicks the TO DO TODAY button in Main Menu |
| Precondition | Participant wants to view a list of habits that needs to do today |
| Postcondition | On success, a list of habits that Participant needs to do today displayed |
| Basic Flow | 1. Participant clicks the TO DO TODAY button in Main Menu. <br/>2. System lists a list of habits that Participant needs to do today. |
| Exceptions | 2. There is no habit needs to do today. <br/>2.1 System displays an empty todo-list. |
| Related User Stories | <ul><li> US 01.07.01: As a participant, I want to see what habits I need to do today.</li></ul> |

### UC 01.06 View My Habits List
| Item | Description |
| --- | --- |
| Use Case Name | View My Habits List |
| Participating Actors | Participant |
| Goal | Participant views My Habits list |
| Trigger | Participant clicks the View My Habits button in Main Menu |
| Precondition | Participant wants to view My Habits list and each habit status |
| Postcondition | On success, a list of Participant's habits and habit statuses displayed |
| Basic Flow | 1. Participant clicks the View My Habits button in Main Menu. <br/>2. System lists a list of Participant's habits, under each habit, a statistical number and a visual bar shows how closely Participant follows the plan. |
| Exceptions | 2. Participant has no habit. <br/>2.1 System displays an empty My Habit list. |
| Related User Stories | <ul><li> US 01.08.01: As a participant, I want for each habit type, a visual and statistical habit status indicator to show how closely I am following its plan.</li></ul> |

## Habit Events

### UC 2.01 Add Habit Event

| Item | Description |
| --- | --- |
| Use Case Name | Add New Habit Event|
| Participating Actors | Participant |
| Goal | Participant adds a new habit event |
| Trigger | Participant clicks "add" button in habit history |
| Precondition | Participant is in habit history screen |
| Postcondition | On success, a new habit event appears in habit history |
| Basic Flow |1. The user clicks "add" button in habit history <br/> 2. The app prompts the user to enter a habit type, optional comment, optional image <br/> 3. The user provides habit type, image and / or comment and selects confirm <br/> 4. The new habit event is now in the user's habit history  |
| Exceptions |3.0 the attached image is larger than 65536 bytes <br/>3.1 the system refuses the image and the user may upload a new image <br/>4.0 the comment on the habit event is more than 20 characters long<br/>4.1 the app refuses to create the habit event until the comment is an appropriate length.|
| Related User Stories | <ul><li>US 02.01.01 As a participant, I want to add a habit event to my habit history when I have done a habit as planned.<br/></li><li> US 02.02.01 As a participant, I want a habit event to have an optional comment of no more than 20 characters.<br/></li><li> US 02.03.01 As a participant, I want a habit event to have an optional photograph to record what happened.</li><li>US 02.07.01 As a system administrator, I want the storage for each photographic image to be under 65536 bytes.<br/></li></ul>|

### UC 2.02 View Habit Event

| Item | Description |
| --- | --- |
| Use Case Name | View Habit Event  |
| Participating Actors | Participant |
| Goal | View the details of a habit event |
| Trigger | From habit history or following screen, user clicks on a habit |
| Precondition | User wants to view the details of a habit |
| Postcondition | User is presented details of the habit event |
| Basic Flow | 1. from habit history screen, the user clicks on a habit event<br/>2. the app displays information about the habit event to the user |
| Exceptions | </br> |
| Related User Stories | US 02.04.01 As a participant, I want to view a given habit event and all its available details. |

### UC 2.03 Edit Habit Event

| Item | Description |
| --- | --- |
| Use Case Name | Edit Habit Event  |
| Participating Actors | Participant |
| Goal | Edit the details of a habit event |
| Trigger | From habit history or following screen, user clicks on a habit, and selects edit |
| Precondition | User wants to edit the details of a habit |
| Postcondition | User has updated the details of the chosen habit event |
| Basic Flow | 1. from the Habit History screen, the user clicks on a habit event<br/>2. the app displays information about that habit event<br/>3. the user clicks "edit"<br/>4. the user is prompted to enter new information for that habit event<br/>5. the user enters the desired information<br/>6. the user clicks "confirm"<br/>7. habit event information is updated in the habit history screen |
| Exceptions | </br> |
| Related User Stories | US 02.05.01 As a participant, I want to edit the details of a habit event of mine. |

### UC 2.04 Delete Habit Event

| Item | Description |
| --- | --- |
| Use Case Name | Delete Habit Event  |
| Participating Actors | Participant |
| Goal | Delete a habit event |
| Trigger | From habit history, user clicks on a habit event, and selects delete |
| Precondition | User wants to delete a habit event |
| Postcondition | Habit event is removed from the app |
| Basic Flow | 1. from the Habit History screen, the user clicks on a habit event <br/>2. the app displays information about that habit event <br/>3. the user clicks "delete" <br/>4. the habit event is removed from their habit history |
| Exceptions | </br> |
| Related User Stories | US 02.06.01 As a participant, I want to delete a habit event of mine. |

### UC 2.05 Change Photo Size Constraint

| Item | Description |
| --- | --- |
| Use Case Name | Change Photo Size Constraint  |
| Participating Actors | System Administrator |
| Goal | Change the constraint of uploaded photo's size |
| Trigger | From habit event detail screen, the system administrator edits the photo size constraint |
| Precondition | System administrator wants to change the constraint of uploaded photo's size |
| Postcondition | System administrator changes the constraint of uploaded photo's size |
| Basic Flow | 1. from habit event detail screen, the system administrator changes the number of photo size constraint and click save button<br/>2. The system saves the new size constraint for the uploaded photo |
| Exceptions | </br> |
| Related User Stories | US 02.07.01 As a system administrator, I want the storage for each photographic image to be under 65536 bytes. |


## Profile

### UC 03.01.01 User Profile 

| Item | Description |
| --- | --- |
| Use Case Name | Login |
| Participating Actors | Administrator and Participant |
| Goal | Log in |
| Trigger | Click log in button |
| Precondition | want to log in |
| Postcondition | log into the app |
| Basic Flow | 1. Participant provides/enters the correct username that is exited in the database.<br/>2.Click Log in button.<br/>3.Participant successfully log into the main menu of the app|
| Exceptions | 1. check if the participant has entered a valid username |
| Related User Stories | Content Cell |



| Item | Description |
| --- | --- |
| Use Case Name | SignUp |
| Participating Actors | Participant |
| Goal | create a new account |
| Trigger | click sign up button |
| Precondition | wants to sign up a new user account |
| Postcondition | successfully signed up an user account |
| Basic Flow | 1. Participant must provide a username that is not already exited in the database.<br/>2.Click signup button.<br/>3.Successfully signed up an new user account. |
| Exceptions | 1. Check if the username is already exited. |
| Related User Stories | Content Cell |



| Item | Description |
| --- | --- |
| Use Case Name | Profile |
| Participating Actors | Participant and Administrator |
| Goal | Each individual Participant will be uniquely identified by the app system and by other Participant |
| Trigger | Participant click sign up button or new user button |
| Precondition | Participant attempt to access the app |
| Postcondition | Once the attempt has been made, the system will assign a unique identification number for the Participant |
| Basic Flow | 1.Participant enters a username <br/>2.Participant click sign up/new user button in the user login screen <br/>3.The system will automatically assigns an unique identification number for the participant and the identification number will be binded with that participant <br/>5.The system will later store all that participant   data using this identification number <br/>6.Other participants can find that participant through this identification number |
| Exceptions | 1.The username cannot be longer than 15 characters. <br/>1.1System will display error message <br/>  1.2System will prompt user to enter a new name |
| Related User Stories | US 03.01.01 |






## Habit History

### UC 04.01.01 View my habit history
| Item | Description |
| --- | --- |
| Use Case Name | View my habit history |
| Participating Actors | Participant    |
| Goal | Participant view the habit history as a list sorted in reverse chronological order |
| Trigger | Participant clicks the HABIT HISTORY button in the main menu |
| Precondition | Participant is log in and want to view the habit history |
| Postcondition | a list of habit history is displayed on MY HABIT HISTORY page, and sorted in reverse chronological order|
| Basic Flow | 1. Participant clicks the HABIT HISTORY button in the main menu.<br/>2. System jumps to my habit history page and displays habit history list sorted in reverse chronological order. |
| Exceptions | 2. No habit history to display.<br/>2.1 Displays an empty list. |
| Related User Stories | UC 04.02.01<br/>UC 04.03.01 |


### UC 04.02.01 Filter my habit history list
| Item | Description |
| --- | --- |
| Use Case Name | Filter my habit history list |
| Participating Actors | Participant    |
| Goal | Participant view only a particular type of habit |
| Trigger | Participant clicks the FILTER button in the my habit history page |
| Precondition | There are some habit histories in the list  |
| Postcondition | show a filtered list that contains only a particular type of habit|
| Basic Flow | 1. Participant clicks the FILTER button in my habit history page.<br/>2. Select a type of habit from HABIT TYPE pop-up menu.<br/>3. System jump to MY HABIT HISTORY page and display habit history list with a particular type of habit. |
| Exceptions | 2. Participant want to cancel the selection.<br/>2.1 The pop-up menu disappears, show MY HABIT HISTORY page. |
| Related User Stories | UC 04.01.01 |


### UC 04.03.01 Search for habit event
| Item | Description |
| --- | --- |
| Use Case Name | Search for habit event |
| Participating Actors | Participant  |
| Goal | Filter the habit history list to show only habit events whose comment text contains a given word |
| Trigger | Participant types a keyword and click on SEARCH FOR HABIT EVENT button |
| Precondition | There are some habit histories in the list and participant wants to view the habit history list whose comment text contains a given word. |
| Postcondition | A filtered history event list whose comment text contains a given word is displayed |
| Basic Flow | 1. The participant enters a keyword in the input box. <br/>2. Participant click SEARCH FOR HABIT ENENT button.<br/>3.System will filt the list based on the keyword.<br/>4.Displays a list of habits containing that keyword.|
| Exceptions |  1. Participant click SEARCH FOR HABIT ENENT button without enter a key word in the input box.<br/>1.1 system displays an error and prompts participant to enter the key word.<br/>1.2 System wait until participant enters the key word.<br/>1.3 Participant give up search.<br/>1.4 Do not change the display.  |
| Related User Stories | UC 04.01.01 |



## Habit Following and Sharing

### UC 05.01.01 Request to Follow

| Item | Description |
| --- | --- |
| Use Case Name | Request for following |
| Participating Actors | Participant |
| Goal | Allow one user to send request for following another user |
| Trigger | Click send follow request |
| Precondition | attempt to follow another user |
| Postcondition | request sent to the user that ones wants to follow |
| Basic Flow | 1.User enters a (name/ID) of the another user that he/she wants to follow in the search bar and hit search <br/>2.The system will look up all the corresponding/possible user profile results by using the input ID/Name and display as a list under the search bar <br/>3.User finds the the one that he/she wants to follow and then hit the send follow request button beside the user profile <br/>4.The system will respond by sending a request notification to that user and pending for confirmation |
| Exceptions | 1.Check if the input user name/ID is existed/valid in the user database <br/>2.Display No Result/Invalid user name or ID <br/>3.If the input user name/ID is already in the following list, then the follow button should be disable|
| Related User Stories | US 05.01.01 |


### UC 05.02.01 Grant Permission to Follow

| Item | Description |
| --- | --- |
| Use Case Name | Confirming/Accepting Follow Request |
| Participating Actors | Participant |
| Goal | Allow users to confirm/accept a follow request sent by another user |
| Trigger | Click the confirm/accept button |
| Precondition | User wants to give permission to another user to follow his/her habit events  |
| Postcondition | System will then set views and notification permission to the user who sent the request  |
| Basic Flow | 1.User hit the confirm/accept button <br/>2.System will respond by setting notifications when the following user has any new habit activities and permission to view all following users habit informations <br/>3.Add and update the user who sent the follow request as follower in the user who accepted the request <br/>4.Add and update the user who accepted the request as following in the user who sent the follow request   |
| Exceptions |  |
| Related User Stories | US 05.02.01 |


### UC 05.03.01 Following Status

| Item | Description |
| --- | --- |
| Use Case Name | Following Status |
| Participating Actors | Participant |
| Goal | List views of the users that granted follow |
| Trigger | Click the Followings |
| Precondition | Attempt to view followings habit status and events |
| Postcondition | List views of following user habit status and events display on the screen |
| Basic Flow | 1.Click the Following <br/>2.System will create a list views of the following user habit status and events <br/>3.User can view details by scrolling the screen |
| Exceptions |  |
| Related User Stories | US 05.03.01 |


## Geolocation and Maps

### UC 06.01.01 attach location
As a participant, I want to optionally attach my current location to a habit event.

| Item | Description |
| --- | --- |
| Use Case Name | attachLocation|
| Participating Actors | Participant|
| Goal | user attach the location when post habit event |
| Trigger | user choose the attach location option|
| Precondition | user choose the checkbox that attach the location,and user know where he/she is |
| Postcondition | On success, the habit with the attachment of user’s location |
| Basic Flow | 1.System has a checkbox for user to check if attach location<br/>2. User check the box<br/>3.System lists location around,prompting for a selection<br/>4. User browses and choose a correct location<br/>5.system attach the location to habit event|
| Exceptions | 2. User did not check the check box<br/>2.1 system will not attach location<br/>3.system found no location name around<br/>3.1 display no result |
| Related User Stories | US 06.01.01 As a participant, I want to optionally attach my current location to a habit event.|



### UC 06.01.01 show event on map
As a participant, I want to see a map of the habit events (that have locations) from my filtered habit history list.

* UC 06.03.01
As a participant, I want to see a map of the recent habit events (that have locations) from participants I am following.

| Item | Description |
| --- | --- |
| Use Case Name | showEventOnMap |
| Participating Actors | Participant |
| Goal | display the habit events(has location) user wanted on the map |
| Trigger | user choose the show “filtered habit” option/"recent habit" on the map UI |
| Precondition | User knows what he/she wants to be shown and he is at the map screen|
| Postcondition | On success, the system will display the filtered habit event/recent habit event (has location） on map |
| Basic Flow | 1. System prompts the user to choose what kind of event he wants to be shown<br/>2. user choose the  “filtered habit” option/"recent habit"<br/>3.system displays corresponding events on the map|
| Exceptions | 3. user has nobody following/no recent event<br/> 3.1 display nothing |
| Related User Stories | US 06.02.01, US 06.03.01 |


### UC 06.04.01 highlight event
As a participant, I want to highlight habit events of mine or by participants I am following that are within 5 km of my current location.

| Item | Description |
| --- | --- |
| Use Case Name | highlightEvent |
| Participating Actors | Participant |
| Goal | highlight the event user wanted on the map |
| Trigger | user choose the "highlight event" on the map UI |
| Precondition | User or participants he is following has some habit event within 5 km and he is at the map screen|
| Postcondition | On success, the system will highlight the filtered habit event on map |
| Basic Flow | 1. System prompts the user to choose if he want to highlight some events<br/>2. user choose the  “highlight” option<br/>3. system highlight corresponding events on the map|
| Exceptions | 3. user and his following participants has no event within 5 km<br/> 3.1 highlight nothing |
| Related User Stories | US 06.04.01 |


## Offline Behaviour

### UC 07.01 Offline Behaviour: Add/Edit Habit
| Item | Description |
| --- | --- |
| Use Case Name | Offline Behaviour |
| Participating Actors | Participant |
| Goal | Add, edit, and delete habits while offline.<br/> Synchronize changes when a connection is established. |
| Trigger | Participant attempts to use app while not having an internet connection |
| Precondition | The phone does not have an internet connection |
| Postcondition | The phone gains an internet connection and changes are synchronized |
| Basic Flow | 1. Participant uses app while not having an internet connection.<br/>2. Participant clicks Add Button in MY HABITS page.<br/>3. See UC 01.01 Add New Habit<br/>4. Participant clicks a habit item in MY HABITS page.<br/>5. See UC 01.03 Edit A Habit<br/>6. Participant clicks the delete button next to the habit item in MY HABITS page.<br/>7. See UC 01.04 Delete A Habit<br/>8. Participant gains an internet connection, all changes are synchronized  |
| Exceptions | If the participant attempts to use features that are not allowed without an internet connection they will be prompted to connect to the internet and try again |
| Related User Stories | US 07.01.01 |

### UC 07.02 Offline Behaviour: Add/Edit Habit Event
| Item | Description |
| --- | --- |
| Use Case Name | Offline Behaviour |
| Participating Actors | Participant |
| Goal | Add, edit, and delete habit events while offline.<br/> Synchronize changes when a connection is established. |
| Trigger | Participant attempts to use app while not having an internet connection |
| Precondition | The phone does not have an internet connection |
| Postcondition | The phone gains an internet connection and changes are synchronized |
| Basic Flow | 1. Participant uses app while not having an internet connection.<br/>2. Participant clicks Add Button in HABIT HISTORY page.<br/>3. See UC 02.01 Add New Habit<br/>4. Participant clicks a habit event item in HABIT HISTORY page.<br/>5. See UC 02.03 Edit A Habit<br/>6. Participant clicks a habit event item in HABIT HISTORY page.<br/>7. Participant clicks "Delete" button that is shown.<br/>8. See UC 02.04 Delete A Habit<br/>9. Participant gains an internet connection, all changes are synchronized  |
| Exceptions | If the participant attempts to use features that are not allowed without an internet connection they will be prompted to connect to the internet and try again |
| Related User Stories |  |

## Wow-Factor

### UC 08.01 Comment on My Habit
| Item | Description |
| --- | --- |
| Use Case Name | Comment on My Habit |
| Participating Actors | Participant |
| Goal |  Allow user to post a comment on their own habit.|
| Trigger | User clicks on the comment button on one of their Habits |
| Precondition | The phone has a an internet connection |
| Postcondition | A comment is visible on that Habit |
| Basic Flow | 1. User clicks on the comment button on a habit in the MY HABITS page. <br/>2. User is prompted to enter text. <br/> 3. User types their comment and clicks the submit button. <br/>4. The comment is displayed under the habit|
| Exceptions | If the phone is offlline, the user will not be able to access the comment system |
| Related User Stories |  |

### UC 08.02 Comment on another user's habit
| Item | Description |
| --- | --- |
| Use Case Name | Comment on another user's habit |
| Participating Actors | Participant |
| Goal | Allow user to post a comment on another user's habit.|
| Trigger | User clicks on the comment button on another user's Habit |
| Precondition | The phone has a an internet connection |
| Postcondition | A comment is visible on that Habit |
| Basic Flow | 1. User clicks on the comment button on a habit in the FOLLOWING page. <br/>2. User is prompted to enter text. <br/> 3. User types their comment and clicks the submit button. <br/>4. The comment is displayed under the habit|
| Exceptions | If the phone is offlline, the user will not be able to access the comment system |
| Related User Stories |  |

### UC 08.03 Kudos on My Habit
| Item | Description |
| --- | --- |
| Use Case Name | Kudos on My Habit |
| Participating Actors | Participant |
| Goal |  Allow user to give their habit Kudos|
| Trigger | User clicks on the Kudos button on one of their Habits |
| Precondition | The phone has a an internet connection |
| Postcondition | The Kudos counter is incremented for that habit |
| Basic Flow | 1. User clicks on the Kudos button on a habit in the MY HABITS page. <br/>2. The Kudos counter is incremented and displayed under the habit|
| Exceptions | 1. If the phone is offline, the user will not be able to access the kudos system <br/> 2. If the user has already given Kudos to this habit, the Kudos will be removed instead.|
| Related User Stories |  |

### UC 08.04 Kudos on Another User's Habit
| Item | Description |
| --- | --- |
| Use Case Name | Kudos on Another User's Habit |
| Participating Actors | Participant |
| Goal |  Allow user to give another user's habit Kudos|
| Trigger | User clicks on the Kudos button on another user's habit|
| Precondition | The phone has a an internet connection |
| Postcondition | The Kudos counter is incremented for that habit |
| Basic Flow | 1. User clicks on the Kudos button on a habit in the FOLLOWING page. <br/>2. The Kudos counter is incremented and displayed under the habit|
| Exceptions | 1. If the phone is offline, the user will not be able to access the kudos system <br/> 2. If the user has already given Kudos to this habit, the Kudos will be removed instead.|
| Related User Stories |  |