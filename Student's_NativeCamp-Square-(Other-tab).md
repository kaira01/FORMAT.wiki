***
<a name="back-to-top">

## LINKS 

1. [NativeCamp Plaza](#nc-plaza)

    - [Form Validation](#form)

1. [Adding/Editing Topics & Deleting Comments](#add-edit-delete)

    - [Form Validation](#form-add) 

    - [Error Messages](#error)

1. [Topic List](#topic-list)

    - [Form Validation](#form-topic)

</a>

***

<a name="nc-plaza">

## 1. NC Plaza

For posting/ sharing of NC-related topics, users will find this page useful. 

![nc plaza](https://gyazo.com/ac3907ee3aacff6bb635a8e58fdb39ff.png) 

> **Controller Name:** `MessageBoardController` &nbsp; **Routes:** `/message-board`

***

**Trial Membership**

For trial members, this display dialog pops up which will require them to register for a premium plan. Unless the process is completed, they won't be allowed to start a topic/ conversation on the message board. 

<img src ="https://gyazo.com/1d884c46d08cc3dcfe778545ee4acc7a.png" alt="free trial" width=650 />

> **Controller Name:** `MessageBoardController/checkMembership` 

***

**Page Links**

- [contact us](https://github.com/kaira01/FORMAT/wiki/Student's_CS-(Inquiry)-Page#inquiries) 

- [NativeCamp Plaza Usage Rules](https://gyazo.com/e4b6d3f0dd66eada3481bff9aa7eef05.png)

<a name="form">

**Form Validation**

1. **`links`** 

    1.1 Allow opening in new page: `YES`

    1.2 should redirect to the right page/ URL 

1. **`button`** 
   
    2.1 Default State: `Enabled`

    2.2 Clickable: `YES`

    2.3 should redirect to the right page 

</a>

***

<a name="add-edit-delete">

## 2. Adding/ Editing Topics & Deleting Comments 

**A. Adding Topics** 

This page opens when users want to post/ share some topics on the **NativeCamp** Square. If there are no problems, this [display dialog](https://gyazo.com/41e5921c6721b9e6982f6d415f360b62.png) shows up. 

![new topic](https://gyazo.com/7f5ba84992c219d8357c7d1f458c2213.png)

> **Controller Name:** `MessageBoardController/new_topic` &nbsp; **Routes:** `/message-board/new_topic`

***

Submitted comments are posted and can be viewed on the topic list afterward. 

![display topics](https://gyazo.com/6ea7eee5e418440c44c29428229c1b76.png)

> **Controller Name:** `MessageBoardController/detail` &nbsp; **Routes:** `/message-board/detail/*`

**To comment button:**

This opens a dialog box which allows the users to add new comments on top of the initial posts. As comments get longer, it creates a Comment Thread [Example](https://gyazo.com/dcb0fbb713da36aff8e475b5ae7c4e95.png). The page limit is 10 contents per page. 

<img src ="https://gyazo.com/9db76cdf08aa3eaf8e903eca1b9e3342.png" alt="to comments" width=650 />

> **Table Names:** [message_board_votes](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-%28A-to-M%29/#board-votes) | [message_boards](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-%28A-to-M%29/#message-board) | [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-%28N-to-Z%29/#users)  &nbsp; 
**Columns:** `message_board_votes.messageboard_id, message_board_votes.vote, message_board_votes.user_id, message_board_votes.created, message_boards.id, message_boards.parent_id, message_boards.user_id, message_boards.category, message_boards.views, message_boards.message, message_boards.status, message_boards.last_update, message_boards.crawl_flg, message_boards.created, message_boards.modified, message_boards.created_ip, message_boards.modified_ip, users.nickname, users.id` 


***

**B. Editing Topics**

For editing topics, simply selecting the **Edit Topic** link allows users to modify contents. 

<img src="https://gyazo.com/a78520267913e20e405af92d65edb54d.png" alt="edit" width=650 />

> **Controller Name:** `MessageBoardController/edit` &nbsp; **Routes:** `/message-board/edit/*`

***

**C. Deleting Comments**

Deleting comments is only possible when the user created them. Otherwise, deletion would be unlikely. 

<img src="https://gyazo.com/5f3f6c9a110b70b772be875baa07f140.png" alt="delete" width=650 />

> **Controller Name:** `MessageBoardController/delete` 

<img src="https://gyazo.com/fbfcc69db5613c057074b7af2e6b5d6a.png" alt="delete comment" width=650 />

</a>

***

<a name="form-add">

**Form Validation**

1. **`textarea`**

   1.1 Required: `YES`

   1.2 State: `Editable`

   1.3 Maxlength: `1000`

   1.4 Allow Text Wrap: `YES`

1. **`buttons`** 

   2.1 Default State: `YES`

   2.2 Clickable: `YES`

   2.3 should redirect to the right page

1. **`link`** 

   3.1 Allow opening to new tab: `YES`

   3.2 should redirect to the right screen/ URL 

1. **`dropdown`** 

   4.1 Required: `YES`

   4.2 Allow single selection ONLY: `YES`

   4.3 should display the right result based on selected option

</a>

<a name="error">

**Error Messages**

|Conditions|Error Messages|
|--- |:---:|
|_words exceed more than 1000 characters_|"Only up to 1000 characters" ("最大1000文字のみ。")|
|_empty textarea_|"Please enter the content" ("内容を入力してください")|
|_invalid topic_|"Invalid topic" ("無効なトピック")|

</a>

</a>

***

<a name="topic-list">

## 3. Topic List

This section arranges the topics based on the sorting order with update order as the default value. 

- Pagination is 20 display per page. 

- Using the search textbox filters the result based on relevant keywords [Example: aaaaa](https://gyazo.com/ef4c2f735a047fcbb827a08258eeafdd.png). Count of relevant keywords are also displayed beside the search button. 

- The sort option, on the other hand, arranges the list based on condition. [Example: In order of many comments](https://gyazo.com/002df5a1111bffd6ebfdb0dd767f27ad.png)

> **Controller Name:** `MessageBoardController` &nbsp; **Routes:** `/message-board`

<img src="https://gyazo.com/c066634d8d3bd1ce98253e67287081c6.png" alt="topic list" width=650 />

***
<a name="form-topic">

**Form Validation**

1. **`dropdown`** 

   1.1 Required: `NO`

   1.2 Allow single selection ONLY: `YES`

1. **`button`**

   2.1 Default State: `Enabled`

   2.2 Clickable: `YES`

   2.3 should display a list of relevant results based on inputted keywords

1. **`textbox`**

   3.1 Required: `YES`

   3.2 State: `Editable`

   3.3 Allow copy-paste of data: `YES`

1. **`links`** 

   4.1 Allow opening to new page: `YES`

   4.2 should redirect to the right screen/ URL

</a>

</a>

<br />

[Back to TOP](#back-to-top)

***
