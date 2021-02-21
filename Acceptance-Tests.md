# Acceptance Tests for ToDoList Application #

## Create Task ##
**GIVEN**: Data about a task <br/>
**WHEN**: Request for new task is made <br/>
**THEN**: New task is created and displayed to user <br/>
**AND**: System asks user if they want to create another task <br/> <br/>

**GIVEN**: Task is created <br/>
**AND**: User wants to duplicate task <br/>
**WHEN**: User requests to make duplicate or existing task <br/>
**THEN**: Original task is duplicated and displayed <br/> <br/>

**GIVEN**: Task has been completed <br/>
**WHEN**:  User checks off task <br/>
**THEN**:  Task is marked as "Complete" and hidden from default view <br/> <br/>

## Search ##
**GIVEN**: User wants to search for particular item <br/>
**WHEN**: Relevant data is supplied <br/>
**THEN**: System displays relevant items <br/> <br/>

**GIVEN**: User wants to see a certain group of items <br/>
**WHEN**: User selects item group from filter list <br/>
**THEN**: Item group is displayed <br/> <br/>

## Ability to Adjust User Data ##
**GIVEN**: Admin needs to change a user's password <br/>
**WHEN**: Admin selects user from user list <br/>
**AND**: Admin selects "Edit Password" <br/>
**THEN**: Admin enters new password and selects "Save" or "Cancel" <br/> <br/>

## New List ##
**GIVEN**: User wants to create new list <br/>
**WHEN**:  Request is made <br/>
**AND**: System requests "Title" and "Description" <br/>
**THEN**:  List is created and displayed to user <br/> <br/>

**GIVEN**: List is created <br/>
**AND**: User wants to duplicate list <br/>
**WHEN**: User requests to duplicate list <br/>
**THEN**: List is duplicated and displayed to user <br/> <br/>

**GIVEN**: User wants to move task to different list <br/>
**WHEN**:  Task is selected <br/>
**AND**: User clicks "Move Task" and selects destination list <br/>
**THEN**:  Task is moved to destination list <br/> <br/>

## Log In ##
**GIVEN**: User starts application <br/>
**WHEN**: User supplies username and password <br/>
**THEN**: User is granted access to application <br/> <br/>

**GIVEN**: User starts application <br/>
**AND**: User does not have an account created <br/>
**WHEN**: User selects "Create Account" <br/>
**THEN**: Account is created and user is granted access to the application <br/> <br/>

## Log Out ##
**GIVEN**: User wants to exit application <br/>
**WHEN**:  User selects "Sign Out" <br/>
**THEN**:  All user date is saved and list manager is emptied <br/>
**AND**: Application closes <br/> <br/>