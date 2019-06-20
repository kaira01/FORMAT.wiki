
***
<a name="cs-top">

## LINKS

[1. Inquiries](#inquiries)

[2. Contact History](#contact-history)

</a>

***

# CS/ Inquiry

<br />

<a name="inquiries">

## Inquiries

- This is the contact service/ inquiry page that allows users to raise questions regarding any troubles, concerns, issues etc. they've encountered while using **NC** site. 

![cs](https://i.gyazo.com/498f0d7526bc991da2b17b0d69f352fa.png)

> **Controller Name:** `CsController` &nbsp; **Routes:** `/cs/*`

<br />

- Clicking any of the links will open a new page which will display like the one below. This page shows the inquiry items (お問い合わせ項目),  mail address (メールアドレス) and the content of inquiry (お問い合わせ内容) as well.

- If the content of inquiry's field is empty, an error message is displayed:`"Please enter the details of your inquiry." ("お問い合わせ内容を入力して下さい。")`

- A [Retransmission of password is here>](https://github.com/kaira01/FORMAT/wiki/Student's-Login-(Main-Login)#forgotten-passwords) link is provided for those who forgot their password. 

![about registration](https://gyazo.com/32813c1b75bf4573df04fd01a68b8ea1.png)

> **Controller Name:** `CsController` &nbsp; **Routes:** `/cs/*`

***
<br />

- Although all categories follow the same format and style, the value of the inquiry item changes when a different link is chosen. As described in the gif below, the inquiry items changed into login password as soon as the user chooses it. The same thing happens when other links are chosen. 

- On the other hand, only categories 3 (general lessons), 21 (video and audio problems) and 22 (interruption of lessons, etc.) have **The target lesson for inquiries(お問い合わせ対象のレッスン)** dropdown that contains related inquiries. [Example: /cs/22](https://i.gyazo.com/607e595a96ab2b87687aa7fad643c296.png)


[![inquiry items](https://i.gyazo.com/d5d748a027ff0edb327305f30b91b679.gif)](https://gyazo.com/d5d748a027ff0edb327305f30b91b679)


<br />

- Should the users complete their inquiry, clicking the **next** button proceeds them to the confirmation page which allows them to check whether the information they've input is right or wrong. 

![confirm and send](https://i.gyazo.com/4f7004f6fff93a8618b9630e136eccfc.png)

> **Controller Name:** `CsController/confirm_inquiry` &nbsp; **Routes:** `/cs/confirm`

<br />

- Sending the inquiry proceeds here whereas returning will return users to the previous page. 

![complete](https://i.gyazo.com/aa15220e9db7958c77b15642d0d7b19d.png)

> **Controller Name:** `CsController/complete` &nbsp; **Routes:** `/cs/complete`

</a>

<br />


***
***
<a name="contact-history">

<br />

## Contact History

- The contact history is a page where users can review their previous inquiries. 

- All submitted inquiries are displayed and listed in descending order according to the submission date. Users can view them anytime. 

- For filtered results, a search bar is available that will ask users to **enter keyword (キーワードを入力)** to display a list of possible outputs. 

![cs history](https://i.gyazo.com/cec587ec18dcb4cb13164840c7b92f26.png)

> **Controller Name:** `CsController/history` &nbsp; **Routes:** `/cs/history`

<br />

- Here is an example of a certain inquiry which contains a **Content of Inquiry (お問い合わせ内容)** textarea that will allow users to provide a follow-up feedback or short replies. As contents are written and submitted by clicking the **Reply(返信する)** button, succeeding contents will then be displayed next to their initial inquiry.

![no reply cs](https://i.gyazo.com/f749ecc6d0783c063e0d21b79f012e08.png)

> **Controller Name:** `CsController/history_detail` &nbsp; **Routes:** `/cs/history_detail`

> **Table Name:** [inquiries](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#inquiries) &nbsp; **Columns:** `id, user_id, category, created, message, id, admin_id`

> **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#users) &nbsp; **Column:** `nickname`

</a>

<br />

[Back to TOP ](#cs-top)

***

