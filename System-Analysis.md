# Use Cases & Diagram for ToDoList Application<br/>
**Use Case Diagram:** <br/>
![alt text] (/ToDoList.wiki/Image/ToDoList_UseCase_Diagram.jpeg)<br/>

**Create Task:** <br/>
| User                                   | System                                                                                                                             |
|----------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| 1.Requests to make a new task          |                                                                                                                                    |
|                                        | 2.Asks for data User wants to input for task                                                                                       |
| 3.Inputs data about task               |                                                                                                                                    |
|                                        | 4.Stores data and tells user the task<br>was successfully created and displays the<br>info back to the user to confirm the details |
| 5.Confirms that everything is all good |                                                                                                                                    |
|                                        | 6.Asks if the User wants to create another <br>task                                                                                |
| 7.Answers Yes or No                    |                                                                                                                                    |
<br/>
**Search:**<br/>
| User                                                         | System                                                                                                   |
|--------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| 1.Inputs data relevant to desired task<br>and presses search |                                                                                                          |
|                                                              | 2.iterate through tasks looking for keywords<br>based on User input and then displays <br>relevant tasks |
| 3.Selects desired task                                       |                                                                                                          |
|                                                              | 4.Opens task                                                                                             |
| 5.Goes about doing what is desired<br>with said task         |                                                                                                          |
<br/>
**Ability to Adjust User Data:**<br/>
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
|                                                                 | 9.If Saved, the password is updated<br>on the user if not the temporary<br>password is thrown out |