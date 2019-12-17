# Design and Planning


## Team 12
Service Name: Meetingoverflow

Members:
- Taeyoung Jang <2012-12506> [tyj9327@gmail.com](mailto:tyj9327@gmail.com)
- Sangyeon Na <2012-12477> [tiddus@snu.ac.kr](mailto:tiddus@snu.ac.kr)
- Chaemin Im <2013-10138> [coals1153@snu.ac.kr](mailto:coals1153@snu.ac.kr)
- Yeji Ahn <2015-15838> [yjahnn@snu.ac.kr](mailto:yjahnn@snu.ac.kr)

Version 2.0




## Overall Description 
Meetingoverflow is a powerful service that allows you to write and manage your meeting notes efficiently and helps you visualize the flow of your meeting


## System Architecture
<img width="463" alt="스크린샷 2019-12-17 오후 8 26 35" src="https://user-images.githubusercontent.com/35886730/70994658-0da0ee80-2112-11ea-9c0c-8aa6d0fb09db.png">


## Models
### E-R Diagram
<img width="651" alt="스크린샷 2019-12-17 오후 9 13 12" src="https://user-images.githubusercontent.com/35886730/70994765-42ad4100-2112-11ea-87e4-6890bb076b1e.png">

- Rectangle stands for entity set, diamond stands for relationship set, and symbols at the end of each lines represent mapping cardinality constraints (Detail is described by the following image). Entity attributes are listed inside entity rectangle, and underlined attribute indicates primary key.

### Schema
<img width="635" alt="스크린샷 2019-12-17 오후 9 14 17" src="https://user-images.githubusercontent.com/35886730/70994835-62446980-2112-11ea-9bd7-643d4f2ab473.png">

- Here is the relation schema diagram based on E-R diagram. This is also the structure of Django models.
- Rectangle stands for relation schema. Schema attributes are listed inside relation rectangle. Underlined attribute indicates primary key, and arrow represents foreign key constraints. Since Django saves whole object for foreign key, this diagram also follows the convention of Django.


## View
Here is the interface of view design 

<img width="666" alt="스크린샷 2019-12-17 오후 9 16 01" src="https://user-images.githubusercontent.com/35886730/70994945-a20b5100-2112-11ea-95cd-7b4efb462721.png">

The functionality and the requirement for each page are described as below. 

1.  Sign Up Page ( /signup )
    * Sign up a new user
    * Get 'email', 'password', 'nickname' as user inputs.
    * Check the 'email' and 'password' validation
    * All inputs are required to sign up
    * If user clicks the sign up button, navigate to Dashboard Page
2.  Sign In Page ( /signin )
    * Sign In user
    * Get 'email', 'password' as user inputs.
    * Provide google login
    * If user clicks the sign in button, navigate to Dashboard Page

3.  DashboardPage(/:workspace_name/:w_id)
    * Workspace dashboard page
    * User can see all agendas of the workspace
    * User can see all todos assigned to this user
    * User can see all previous notes
    * If user clicks invite member button, the modal popped up and can invite new member to this workspace
    * If user clicks agendas, navigate to Note Page discussed that specific agenda
    * If user clicks todos, navigate to Note Page assigned to logged in user
    * If user clicks previous meeting note, navigate to Note Page
    * If user clicks create new meeting note button, navigate to Basic Note Info Page for creating new note

4.  WorkspaceSettingPage(/:workspace_name/:w_id/setting) 
    * Workspace setting page

5.  BasicNoteInfoPage(/:workspace_name/:w_id/create)
    * Workspace create page
    * User can set basic note information. ex) title, meeting datetime, participants, tags ... 

6.  NoteLeftPage(/:workspace_name/:w_id/:note_title/:n_id)
    * Note Left Page
    * User can see all contents about meeting
    * User can modify basic note infomation directly
    * User can modify layout by drag and drop
    * If user clicks block icons located in, new blocks be created
    * If user clicks the block, Note Right Page Unfocus change to Note Right Page Focus, after then user can modify contents
    * If user clicks the block already clicked, Note Right Page Focus change to Note Right Page Unfocus
    * If user clicks auto typing button, ML auto typing activate and all speechs are recorded. If user clicks delete note button, note is deleted

7.  NoteRightPageUnfocus(/:workspace_name/:w_id/:note_title/:n_id)
    * Note Right Page in unfocus status
    * User can see all previous meeting note
    * If user clicks previous meeting note, Note Left Page of specific note appears below If user clicks delete block button, block is deleted

8.  NoteRightPagefocus(/:workspace_name/:w_id/:note_title/:n_id) Note Right Page in focus status
    * User can modify contents of specific block.

## Controller Design

<img width="687" alt="스크린샷 2019-12-17 오후 9 16 36" src="https://user-images.githubusercontent.com/35886730/70995177-455c6600-2113-11ea-83b5-99d7b6b45904.png">

This is a controller design which connects view part (frontend) and model part (backend). The arrows that connect from view part to model part are http request with user inputs from view, and the arrows that connect from model part to view part represent http response with data from model. Above the arrow is an API that controller uses to transfer JSON data below the arrow.

## Design Detail
### Frontend Design
Frontend Components

<img width="570" alt="스크린샷 2019-12-17 오후 9 23 16" src="https://user-images.githubusercontent.com/35886730/70995364-b734af80-2113-11ea-884e-50131d79b3c7.png">

<img width="542" alt="스크린샷 2019-12-17 오후 9 23 45" src="https://user-images.githubusercontent.com/35886730/70995366-b865dc80-2113-11ea-92cd-499cc37c05ad.png">

### Frontend Algorithms
#### Containers
Dashboard
1. Left Bar
    * handleCreateWorkspace(): Create new workspace.
    * handleChangeWorkspace(): Change to another workspace. 
    * handleInviteMembers(): Renders modal that user can search other teammates and invite them to the workspace.
    * handleCreateNote(): Render the basic info modal page for creating new meeting note. 

2. Dashboard Block
    * handleClickDashboardBlockAgenda(): Redirect to the specific note page that contains the agenda.
    * handleClickDashboardBlockTodo(): Redirect to the specific note page that contains the todo.

3. Dashboard Note
    * handleClickDashboardBlockNote(): Redirect to the specific previous note page.

Note
1. Note Left
    * handleChangeTitle(note_title:string): Save input value of note title typed by user.   
    * handleChangeDatetime(meeting_date: datetimefield): Save input value of date time typed by user.
    * handleAddParticipant(): Add participants list to the meeting note. 
    * handleStartAutoTyping(): Start the auto-typing speech-to-text ML feature. 
    * handleCompleteMeeting(): Complete the auto-typing speech-to-text ML feature.

2. Note Right Unfocus
    * handleClickPreviousNote(): Shows the overview of the specific previous note. 

3. Note Right Unfocus
    * handleDeleteNote(): Delete the specific meeting note. 

4. Basic Info Modal
    * handleChangeNoteTitle(note_title: string): Save input value of note title typed by user.
    * handleChangeMeetingDate(meeting_date: datetimefield): Save input value of meeting date typed by user.
    * handleChangeParticipant(participant: string[]): Save input value of participants typed by user.
    * handleChangeLocation(location: string): Save input value of location typed by user. 
    * handleChangeTags(tags: string[]): Save input values of tags typed by user. 
    * handleChangeNumberOfAgenda(number_of_agenda:int): Save input value of the number of agendas typed by user.
    * handleCreateCancel(): Cancel the creation of note page.
    * handleCreateConfirm(): Confirm the input values, and redirects to the creating note page.

Blocks
1. Block Expanded Agenda
    * handleChangeTitle(agenda_title: string): Save input value of title typed by user. 
    * handleChangeDiscussion(agenda_discussion: string): Save input value of discussion typed by user.
    * handleChangeTodo(agenda_todo: Todo): Save input value of todos typed by user. 
    * handleCreateTodo(): Add new todo block to the agenda.
    * handleAssignTodo(): Renders teammates name list so that one can assign todos.
    * handleCreateSubBlock(): Add subblock to the agenda. 

Sign
1. Sign in
    * handleChangeEmail(user_email: string): Save input value of email typed by user. handleChangePassword(user_password: string): Save input value of password typed by user.
    * handleSignIn(user_email: string, user_password: string): Make registered user signed in. If user_email and user_password do not match, alert the user that email or password is wrong. If sign in is successful, redirect to the dashboard page.
    * handleNavigateSignUp() : Redirect to Sign Up page.

2. Sign Up
    * handleChangeEmail(user_email: string) : Save input value of email typed by user. handleChangePassword(user_password: string): Save input value of password typed by user.
    * handleChangeNickname(user_nickname: string): Save input value of nickname typed by user.
    * handleSignUp(user_email: string, user_password: string, user_nickname: string): Make a new user. If user_email or user_nickname is already used, alert the user to use other email or nickname. If sign up is successful, redirect to the dashboard page. 
    * handleNavigateSignIn() : Redirect to Sign In page.


#### Components
Dashboard
1. Dashboard Block Agenda
    - handleNavigateAgenda(): Redirect to the specific note page that contains the agenda. 
    - handleNavigateRelativeTodos(): Redirect to the specific note page that contains the todo.
2. Dashboard Block Todo
    - handleNavigateTodos(): Redirect to the specific note page that contains the todo.
    - handleToggleDone(): Change Todo status from undone to done. 
3. Dashboard Block Summary

Note
1. Note Left Bar
    * handleAddTextBlock(): Add text block to the note. 
    * handleAddAgendaBlock(): Add agenda block to the note. 
    * handleAddImageBlock(): Add Image block to the note. 
    * handleAddTodoBlock(): Add Todo block to the note.

Blocks
1. Block Text 
    - handleChangeTitle(content: string): Save input value of content typed by user. 
2. Block Image
    - handleChangeImage(content: Image): Save image file of content uploaded by user. 
3. Block Calendar
    - handleChangeCalendar(content: Calendar): Save calendar object uploaded by user. 
4. Block Table
    - handleChangeTable(content: Table): Save table object of content that is uploaded by user. 
5. Block Todo
    - handleChangeTodo(content: string): Save input value of todo typed by user. 
    - handleChangeStatus(is_done: boolean): Save todo status designated by user. 
    - handleAssign(): Renders teammates name list so that one can assign todos to teammates.
6. Block Preview Agenda
    - handleClickToDetail(): Renders detailed preview page of agenda. 
7. Block Preview PDF
    - handleClickToDetail(): Renders detailed preview page of PDF file.

## Backend Design

## Implementation Plan

## Testing Plan
### Unit Testing
Every components and modules should be tested. In each sprint, we would test implemented modules by following frameworks. We expect the code coverage is over 90%.
- React: Enzyme & Jest 
- Django: Python unit test

### Functional Testing
Every APIs should be tested. As in hw2 and hw3, we will use following frameworks and mock data
to test. In sprint 3, we would cover test RESTful API about authentication, plane, and photo. In sprint 4, we would test API about reply.
- React: Enzyme & Jest 
- Django: Python unit test

### Acceptance & Integration Testing
Cucumber automatically maps user stories into tests for user and provides testing without a human in the loop to perform the actions, so we will use Cucumber for acceptance testing. For integration testing, we will use Travis CI.
- Acceptance Testing: Cucumber 
- Integration Testing: Travis CI

## External APIs
[React Beautiful Dnd](https://github.com/atlassian/react-beautiful-dnd)

[CK Editor 5](https://ckeditor.com/ckeditor-5/)

[Google Cloud Speech API](https://cloud.google.com/speech-to-text/?hl=ko&utm_source=google&utm_medium=cpc&utm_campaign=japac-KR-all-ko-dr-bkws-all-super-trial-e-dr-1003987&utm_content=text-ad-none-none-DEV_c-CRE_263264136857-ADGP_Hybrid+%7C+AW+SEM+%7C+BKWS+~+T1+%7C+EXA+%7C+ML+%7C+1:1+%7C+KR+%7C+ko+%7C+Speech+%7C+google+cloud+speech+api+%7C+en-KWID_43700031880239658-kwd-203288730727&userloc_1009871&utm_term=KW_google%20cloud%20speech%20api&gclid=CjwKCAiAluLvBRASEiwAAbX3GZAmnF9TLqTBSe6XOOQzTtUAofftknJMQ9cP_t2umlTaYUPh3uorwRoCNEEQAvD_BwE)