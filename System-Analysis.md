# Use Cases & Diagram for ToDoList Application<br/>
**Use Case Diagram:** <br/>
![alt text] (/ToDoList.wiki/Image/ToDoList_UseCase_Diagram.jpeg)<br/>

**Create Task:** <br/>
<p>
| User                                   | System                                                                                                                             |
|----------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| 1.Requests to make a new task          |                                                                                                                                    |
|                                        | 2.Asks for data User wants to input for task                                                                                       |
| 3.Inputs data about task               |                                                                                                                                    |
|                                        | 4.Stores data and tells user the task<br>was successfully created and displays the<br>info back to the user to confirm the details |
| 5.Confirms that everything is all good |                                                                                                                                    |
|                                        | 6.Asks if the User wants to create another <br>task                                                                                |
| 7.Answers Yes or No                    |                                                                                                                                    |<p/>
<br/>
**Search:**<br/>
<p>
| User                                                         | System                                                                                                   |
|--------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| 1.Inputs data relevant to desired task<br>and presses search |                                                                                                          |
|                                                              | 2.iterate through tasks looking for keywords<br>based on User input and then displays <br>relevant tasks |
| 3.Selects desired task                                       |                                                                                                          |
|                                                              | 4.Opens task                                                                                             |
| 5.Goes about doing what is desired<br>with said task         |                                                                                                          |<p/>

**Ability to Adjust User Data:**<br/>
<p>
| Admin                                                           | System                                                                                            |
|-----------------------------------------------------------------|---------------------------------------------------------------------------------------------------|
|                                                                 | 1.Displays User List                                                                              |
| 2.Select a User                                                 |                                                                                                   |
|                                                                 | 3.Display User info and have option<br>to change user password                                    |
| 4.Clicks edit password                                          |                                                                                                   |
|                                                                 | 5.Asks for new password                                                                           |
| 6.Inputs data and hits confirm                                  |                                                                                                   |
|                                                                 | 7.Temporarily stores data in case of<br>cancel                                                    |
| 8.Either selects Save or Cancel<br>and is returned to user list |                                                                                                   |
|                                                                 | 9.If Saved, the password is updated<br>on the user if not the temporary<br>password is thrown out |<p/>

**New List Use Case:**<br/>
<p>
| User                                | System                                                                                                                                                                                                                      |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1. User requests to make new list.  |                                                                                                                                                                                                                             |
|                                     | 2. System asks for "Title" and "Description".                                                                                                                                                                               |
| 3. User enters requested data.      |                                                                                                                                                                                                                             |
|                                     | 4. System creates new list with appropriate Title<br>and description. A message is displayed informing<br>the user that the list creation was successful.<br>System asks user if they would like to create another<br>list. |
| 5. User responds Yes or No.         |                                                                                                                                                                                                                             |<p/>
|                                     | 6. If yes, return to Step 2. If no, exit.     
<br/>
**Log In Use Case:** <br>
<p>
| User                                    | System                                                                                                        |
|-----------------------------------------|---------------------------------------------------------------------------------------------------------------|
| 1. User wants to log in.                |                                                                                                               |
|                                         | 2. System asks for username and password.                                                                     |
| 3. User supplies requested information. |                                                                                                               |
|                                         | 4. System verifies user input. If accepted, allow user<br>   into application. If rejected, return to Step 2. |<p/>              

**Log Out Use Case:**<br/>
<p>
| User                        | System                                                                                     |
|-----------------------------|--------------------------------------------------------------------------------------------|
| 1. User requests to Log Out |                                                                                            |
|                             | 2. System saves User data. List manager<br>is emptied and screen is returned to<br>Log In. | <p/>                                                                                                                                                               |