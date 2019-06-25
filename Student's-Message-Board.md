
***
<a name="back-to-top">

## LINKS 

[1. NativeCamp Plaza](#nc-plaza)

 - [Topic & Comment Conditions](#tcc)

[2. Topic List](#topic-list)

</a>

***
# MESSAGE BOARD

**NativeCamp's** message board allows everyone to post a topic and start a conversation with other learners. It provides a space where learners can interact, learn and share information together, allowing greater learning and continuity when developing English skills. Comments, stories and other concerns related to **NC** can also be posted. 

Accessing the message board is easy. Users only have to visit the 'Native Camp Square' under the "Other" tab and they will be directed to the page. It is also found at the bottom of /mypage in which it takes the form of a banner. 



<br />

<a name="nc-plaza">

## NC Plaza

- In order to post topics, questions, concerns, etc., users will only have to click the **Create New Topic** button. Doing so opens a new page for adding a new topic.

- LINKS: [contact us](https://github.com/kaira01/FORMAT/wiki/CS-(Inquiry)#inquiries) , [NativeCamp Plaza Usage Rules](https://gyazo.com/e4b6d3f0dd66eada3481bff9aa7eef05.png)

![nc plaza](https://gyazo.com/ac3907ee3aacff6bb635a8e58fdb39ff.png) 

> **Controller Name:** `MessageBoardController` &nbsp; **Routes:** `/message-board`

<br />

_Adding a New Topic:_

![new topic](https://gyazo.com/7f5ba84992c219d8357c7d1f458c2213.png)

> **Controller Name:** `MessageBoardController/new_topic` &nbsp; **Routes:** `/message-board/new_topic`

- Clicking the **create** button with a blank entry returns an error message. `"Please enter the content" ("内容を入力してください")`.

- Once completed and the system found no errors, the create button will open a [dialog box](https://gyazo.com/41e5921c6721b9e6982f6d415f360b62.png) next. 


<br />

***
<a name="tcc">

**Topic & Comment Conditions**

- For editing topics, simply selecting the **Edit Topic** link allows users to make or cancel changes made.

![edit topic](https://gyazo.com/6ea7eee5e418440c44c29428229c1b76.png)

> **Controller Name:** `MessageBoardController/edit` &nbsp; **Routes:** `/message-board/edit/*`

<br />

- When the **To comment** button is click, it allows the users to include additional comments which will create a thread of comments eventually. 


_Include additional comments:_

<img src ="https://gyazo.com/9db76cdf08aa3eaf8e903eca1b9e3342.png" alt="to comments" width=650 />

> **Controller Name:** `MessageBoardController/detail` &nbsp; **Routes:** `/message-board/detail/*`

<br />


***

> **Table Name:** [message_board_votes](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#board-votes) &nbsp; 
**Columns:** `messageboard_id, vote, user_id, created` 

> **Table Name:** [message_boards](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#message-board) &nbsp; 
**Columns:** `id, parent_id, user_id, category, views, message, status, last_update, crawl_flg, created, modified, created_ip, modified_ip` 

> **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#users) &nbsp; 
**Columns:** `nickname, id` 

***

<br />

_Comment Thread:_

![comment thread](https://gyazo.com/dcb0fbb713da36aff8e475b5ae7c4e95.png)

> **Controller Name:** `MessageBoardController/detail` &nbsp; **Routes:** `/message-board/detail/*`

- An error message, `"Please enter the content" ("内容を入力してください")`is displayed when data is not entered. 

- Liking :thumbsup: and unliking :thumbsdown: comments can only be done ONCE. 

<br />

- While adding comments is possible, deleting them is also likely. But removing contents can only be possible if the user created them. Deleting other contents on the topic list not owned by a user is unlikely. 

<img src="https://gyazo.com/fbfcc69db5613c057074b7af2e6b5d6a.png" alt="delete comment" width=650 />

> **Controller Name:** `MessageBoardController/detail` &nbsp; **Routes:** `/message-board/detail/*`

</a>
</a>
<br />

***
***
<br />

<a name="topic-list">

## Topic List

- Found at the bottom of the message-board, the topic list presents all the topics made with the topic name and the number of comments right next to it.

- By default, the sorting condition is update order. This means that the first topic on display receives the latest update. 

<img src="https://gyazo.com/c066634d8d3bd1ce98253e67287081c6.png" alt="topic list" width=650 />

> **Controller Name:** `MessageBoardController` &nbsp; **Routes:** `/message-board`

- In order for users to easily navigate through the lengthy topics and find a particular content, both [search bar and sort](https://gyazo.com/537954ea27a932c6c949232fdce80514.png) can be used. 

- Using the right keywords on the search bar display relevant topics. [Example: aaaaa](https://gyazo.com/ef4c2f735a047fcbb827a08258eeafdd.png). 

- The sort option, on the other hand, arranges the list based on condition. [Example: In order of access](https://gyazo.com/6f7a83a5480aa6c562fb45bd48ac9b71.png). 

</a>

<br />

[Back to TOP](#back-to-top)

***
