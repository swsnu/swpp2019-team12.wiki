# Requirements and Specification

## Team 12

Services Name: Meetingoverflow

Member

-   Taeyoung Jang <2012-12506> tyj9327@gmail.com
-   Sangyeon Na <2012-12477> tiddus@snu.ac.kr
-   Chaemin Im <2013-10138> coals1153@snu.ac.kr
-   Yeji Ahn <2015-15838> yjahnn@snu.ac.kr

Version 1.0



## Project Abstraction

During the team meeting, all the members speak a lot and documenting all the ideas and issues is critical for a further progress. However, some tools as a documentation tool never can satisfy users. So our service _**Meetingoverflow**_, solves these problems of inconvenience and helps writing and managing meeting note in a more organized way by providing powerful functionalities.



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
-   Providing only blank pages make writing meeting notes inconvenient.
-   Meeting participants want to keep a record of their meeting and share it together in real-time.
-   Meeting participants want to save all their meeting notes in one shared workspace.
-   It will be more useful to keep track of continuous meetings with same label.
-   Meeting participants want to see the flow of their meeting; Agendas they discussed in the specific meeting, or Todos assigned in the specific meeting.



## User Stories

### Story#1: Create Meeting Note 

**Feature**: Create a Meeting Note

**Actors**: Participants of any kinds of meeting.

**Precondition**: User needs to be logged in, and also be participated in a specific workspace.

**Trigger**: Click "*Create Meeting Note*" button.

**Scenario**:

1.  After logging in to a participating workspace, user can create a new meeting note.
2.  In creating a meeting note page, user can add or delete or modify blocks that Meetingoverflow provides(ex. agenda block/text block/todo block/image block) freely.
3.  User can create agenda blocks per each agenda, and inside the agenda block, user can write details of the meeting with all the blocks we provide(ex. text block/image block/todo block).
4.  User can assign workspace participants to each Todos.
5.  User can label important keywords to each meeting and their meeting agendas.

**Exception:**

1.  Agenda block must contain at least one block inside itself.

**Acceptance Test:**

1.  User can create new meeting note.
2.  Clicking block create buttons on the left side of the note writing page, the block should appear.
3.  User can change the position of the blocks by drag and drop.
4.  User can create new blocks inside the agenda block by clicking buttons inside the agenda block.
5.  When creating new Todos, the screen displays the participants of the workspace who can be assigned.
6.  The meeting note is saved automatically.



### Story#2: Overview the Flow of the Meeting 

**Feature**: Overview the flow of the meeting in the dashboard page.

**Actors**: Those who want to check the flow of their meeting.

**Precondition**: User has to be logged in, and previous meeting notes should exist.

**Trigger**: Enter the specific workspace

**Scenario**:

1.  Dashboard page displays the progress of the meeting.
2.  If user want to see the detailed agendas and todos, user can choose the meeting note of a specific date.
3.  When clicking specific meeting note, agendas and todos inside it should appear.
4.  After completing Todo, user clicks 'Done' button.

**Acceptance Test**:

1.  After logging in the main page of workspace renders the all the meeting notes included in that workspace.
2.  If there is completed Todo, user can click 'Done' checkbox. This deactivates todo.
3.  Clicking specific meeting note will make agendas and todos inside it appear.
4.  Clicking open meeting note button in the dashboard page leads to that original note page.



### Story#3: Using Auto Typing

**Feature**: Providing STT(Speech to Text) Feature (ML)

**Actors**: Those who want their meeting auto-typed.

**Precondition**: User should be on the creating meeting note page.

Trigger: Click the 'Start STT' button.

**Exception** :Service should prevent a situation which users create several speedwritings by clicking 'Start STT' button and 'Stop' button repeatedly.

**Scenario**:

1.  Users keep participate in the meeting.
2.  User can terminate the recording by clicking Stop button or quitting writing the meeting note.
3.  The service automatically save the speedwriting of the meeting.
4.  User can check the speedwriting of the meeting in the right side of the note writing page.

**Acceptance Test**:

1.  User clicks 'STT' button inside the meeting note.
2.  Space which renders text pops up in the right side of the screen, and processed text is stacked in the space.
3.  Meeting note which had used the STT feature, the note displays 'Speedwriting' button on the right side of the screen.
4.  When clicking the 'Auto-type' button, the voice record processed text is displayed in the right side of the note writing page.



## User Interface Description

(The numbers in mockup is mapped to description numbers)

<img width="1178" alt="User_Interface" src="https://user-images.githubusercontent.com/34740877/66252204-8c34f380-e793-11e9-84da-c60b4ad04b81.png">

1.  If a user clicks New Meeting button, *'Template Select'* page pops up. In this page, the user can add or emit template blocks(components) by checkbox. At least one *'Agenda'* block should be selected, or the *'Confirm'* button will be disabled.
2.  After clicking the confirm button in the Template Select pop-up page, the user will be redirected to a Meeting Note page. This page consists of several blocks selected in the previous stage. The user can fill in these blocks freely. Also, any block can be deleted by pressing *'Delete'* button.
3.  The user can add additional blocks by pressing *'Add Blocks'* button. A pop-up page similar with the *'Template Select'* page will appear. Blocks that cannot be added more will be disabled.
4.  The user will be redirected to the *'Meeting Note'* page after selecting the *'Confirm'* button in the *'Add blocks'* page.
5.  As the user click any block in the *'Meeting Note'* page, a detail about selected block appears in the right section of the browser. Here, the user can write down contents and add *'TODOs'* . There are *'Assign to ...'* button in a *'TODO'* block, which shows every assignable participants' list when clicked. The user can choose multiple assignees. The block can be deleted by pressing *'Delete'* button.
6.  The user can finish creating or editing the meeting page by pressing *'Complete Meeting'* button, and will be redirected to the *'Dashboard'* page. Agendas and TODOs discussed in the meeting is going to be added automatically. Also, new 'Meeting Note' will be also added in the 'Meeting Note Overview' section.
7.  While creating a new 'Meeting Note', the user can press the 'Auto Typing' button and activate the 'Speech to Text' feature. Every speech of meeting participants' will be translated into text, tagged by the speakers line by line automatically through the AI. This text will be attached to the 'Meeting Note' so that the user can take a look at it afterward.
8.  Selecting one of the Meeting Notes or TODOs in the Dashboard, the user will be redirected to the specific 'Meeting Note' page and check the details.