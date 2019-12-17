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


## Models

## View

## Controller Design

## Design Detail

## Frontend Algorithms
### Containers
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


### Components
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