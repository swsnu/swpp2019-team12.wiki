# Project Requirements and Specification

## Team 12

Services Name: Smart Meeting Note

Member

-   Taeyoung Jang <2012-12506> tyj9327@gmail.com
-   Sangyeon Na <2012-12477> tiddus@snu.ac.kr
-   Chaemin Im <2013-10138> coals1153@snu.ac.kr
-   Yeji Ahn <2015-15838> yjahnn@snu.ac.kr

Version 1.0



## Project Abstraction

During the team meeting, all the members speak a lot and documenting all the ideas and issues is critical for a further progress. However, some tools as a documentation tool never can satisfy users. So our service _**Smart Meeting Note**_, solves these problems of inconvenience and helps writing and managing meeting note in a more organized way by providing powerful functionalities.



## Competitive Analysis

There are two competitors in documention tool service: 'Google Docs' and 'Notion'.

-   Google Docs

    -   Pros: Participants of the meeting can easily share documents.

    -   Cons: Managing documents by the unit of workspace is complicated, and users cannot upload files inside the document.

-   Notion

    -   Pros: Users also can easily share documents, and users can easily manage documents by the unit of workspace.
    -   Cons: But because notion is not specialized in meeting notes, users cannot check the flow or the progress of meetings easily.



## Customer Needs

-   Having a meeting is inevitable for any group. (e.g. team project in school, many types of meetings in company, etc.)
-   Meeting participants would want to keep a record of their meeting and share it together simultaneously.
-   It will be more useful to keep track of continuous meetings about the same subject.
-   Meeting participants would not only want to get a gist of the overall meetings, but also want to see their assigned TODOs at a glance.



## User Stories

### Story#1: Create Meeting Note 

**Feature**: Create a Meeting Note

**Actors**: Participants of any kinds of meeting.

**Precondition**: User needs to be logged in, and also be participated in a specific workspace.

**Trigger**: Click "*Create Meeting Note*" button.

**Scenario**:

1.  After logging in to a participating workspace, user can create a new meeting note.
2.  In creating a meeting note page, user can add or delete or modify the components of template(ex. agenda block/graph/calender/image) freely.
3.  User can create agenda blocks per each agenda, and inside the agenda block, user can write details of the meeting and Todos.
4.  User can assign workspace participants to each Todos.
5.  User can tag important keywords to each meeting and save the meeting note by clicking Completed button.

**Exception:**

1.  The meeting note must include at least one agenda block.
2.  If user puts no input to the meeting note, the save button should be deactivated.

**Acceptance Test:**

1.  When clicking 'create meeting note' button in the workspace, the screen displays selectable template options.
2.  User can select appropriate meeting note template and create new meeting note.
3.  When clicking the + button located at the right bottom side of creating new meeting note page, addable elements appears.
4.  User can change the position of the component by drag and drop.
5.  If the agenda block is focused, the block is expanded on the right panel.
6.  User can create new Todos by + button inside the agenda block.
7.  When creating new Todos, the screen displays the participants of the workspace who can be assigned.
8.  User can save the meeting note by clicking the complete button.



### Story#2: Overview Previouse Meeting Note 

**Feature**: Overview previous meeting notes.

**Actors**: Those who want to check their TODOs and previous meeting notes

**Precondition**: User has to be logged in, and previous meeting notes should exist.

**Trigger**: Enter the specific workspace

**Scenario**:

1.  Workspace home webpage displays the progress of agendas, Todos assigned to each user, and the flow of the previous meeting notes.
2.  If user want to see the detailed content, user can choose the meeting note of a specific date.
3.  When clicking Todo, user can see the meeting note containing corresponding Todo.
4.  After completing Todo, user clicks 'Done' button.

**Acceptance Test**:

1.  After logging in the main page of workspace renders the progress of agendas, Todos assigned to each user and the flow of the previous meeting notes.
2.  If there is completed Todo, user can click 'Done' checkbox. That Todo moves to the list of completed Todos.
3.  Clicking specific agenda leads to the meeting note of that agenda.
4.  Selecting specific date leads to the meeting note of that date.
5.  User can modify the meeting note by clicking the modifying button.



### Story#3: Using Auto Typing

**Feature**: Providing STT(Speech to Text) Feature (ML)

**Actors**: Those who want to check context of the meeting afterwards

**Precondition**: User should be on the creating meeting note page. Users' voices should be registered in the ML and there is no identical voice.

Trigger: Click the 'Start STT' button.

**Exception:**Service should prevent a situation which users create several speedwritings by clicking 'Start STT' button and 'Stop' button repeatedly.

**Scenario**:

1.  Users keep participate in the meeting.
2.  User can terminate the recording by clicking Stop button or quitting writing the meeting note.
3.  The service automatically save the speedwriting of the meeting sorted by each participant's voice.
4.  User can check the speedwriting of the meeting by clicking 'voice recording' button.

**Acceptance Test**:

1.  User clicks 'STT' button inside the meeting note.
2.  Space which renders text pops up in the right side of the screen, and processed text is stacked in the space.
3.  STT를 사용한 회의록을 선택하면, 화면 우측에 녹음 기록 보기 버튼이 생긴다. Meeting note which had used the STT feature, the note displays 'Speedwriting' button on the right side of the screen.
4.  버튼을 선택하면 저장된 텍스트가 나타난다. When clicking the 'Speedwriting' button, the voice record processed text is displayed.



## User Interface Description

(The numbers in mockup is mapped to description numbers)

<img width="1178" alt="User_Interface" src="https://user-images.githubusercontent.com/34740877/66252204-8c34f380-e793-11e9-84da-c60b4ad04b81.png">

1.  If a user clicks New Meeting button, *'Template Select'*page pops up. In this page, the user can add or emit template blocks(components) by checkbox. At least one *'Agenda'*block should be selected, or the 'C*onfirm'*button will be disabled.
2.  After clicking the confirm button in the Template Select pop-up page, the user will be redirected to a Meeting Note page. This page consists of several blocks selected in the previous stage. The user can fill in these blocks freely. Also, any block can be deleted by pressing *'Delete'*button.
3.  The user can add additional blocks by pressing *'Add Blocks'*button. A pop-up page similar with the *'Template Select'*page will appear. Blocks that cannot be added more will be disabled.
4.  The user will be redirected to the *'Meeting Note'*page after selecting the *'Confirm'*button in the *'Add blocks'*page.
5.  As the user click any block in the *'Meeting Note'*page, a detail about selected block appears in the right section of the browser. Here, the user can write down contents and add *'TODOs'*. There are *'Assign to ...'*button in a *'TODO'*block, which shows every assignable participants' list when clicked. The user can choose multiple assignees. The block can be deleted by pressing *'Delete'*button.
6.  The user can finish creating or editing the meeting page by pressing *'Complete Meeting'*button, and will be redirected to the *'Dashboard'*page. Agendas and TODOs discussed in the meeting is going to be added automatically. Also, new 'Meeting Note' will be also added in the 'Meeting Note Overview' section.
7.  While creating a new 'Meeting Note', the user can press the 'Auto Typing' button and activate the 'Speech to Text' feature. Every speech of meeting participants' will be translated into text, tagged by the speakers line by line automatically through the AI. This text will be attached to the 'Meeting Note' so that the user can take a look at it afterward.
8.  Selecting one of the Meeting Notes or TODOs in the Dashboard, the user will be redirected to the specific 'Meeting Note' page and check the details.