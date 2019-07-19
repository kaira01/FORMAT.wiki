
***
<a name="cs-top">

## LINKS

1. [Inquiries](#inquiries)

1. [Contact History](#contact-history)

</a>

***

<a name="inquiries">

## 1. Inquiries

This is the contact service/ inquiry page that allows users to raise questions regarding any troubles, concerns, issues etc. An empty field displays this result: **`"Please enter the details of your inquiry." ("お問い合わせ内容を入力して下さい。")`**

![cs](https://i.gyazo.com/498f0d7526bc991da2b17b0d69f352fa.png)

> **Controller Name:** `CsController` &nbsp; **Routes:** `/cs/*`

***

**Inquiry Example**

![cs-inquiry](https://gyazo.com/8698fe95798b2ea4809c04f801168969.png) 

***

**Confirm and Send Inquiry**

![confirm and send](https://i.gyazo.com/4f7004f6fff93a8618b9630e136eccfc.png)

> **Controller Name:** `CsController/confirm` &nbsp; **Routes:** `/cs/confirm/*`

***

**Complete the Inquiry**

![complete](https://i.gyazo.com/aa15220e9db7958c77b15642d0d7b19d.png)

> **Controller Name:** `CsController/complete` &nbsp; **Routes:** `/cs/complete`

***

**Inquiry Item Value**

- The value of the inquiry item changes every time a different link is chosen EXCEPT for categories 3 (general lessons), 21 (video and audio problems) and 22 (interruption of lessons, etc) which have **The target lesson for inquiries** dropdown [Example: /cs/22](https://i.gyazo.com/607e595a96ab2b87687aa7fad643c296.png)


[![inquiry items](https://i.gyazo.com/d5d748a027ff0edb327305f30b91b679.gif)](https://gyazo.com/d5d748a027ff0edb327305f30b91b679)

</a>


***

<a name="contact-history">

## 2. Contact History

The contact history is a page where users can review their previous inquiries. All submitted inquiries are displayed and listed in descending order based on submission date. 

- For filtered results, a search bar is available that will ask users to **enter keyword** to display a list of possible outputs. 

![cs history](https://i.gyazo.com/cec587ec18dcb4cb13164840c7b92f26.png)

> **Controller Name:** `CsController/history` &nbsp; **Routes:** `/cs/history`

> **Table Name:** [inquiries](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-%28A-to-M%29/#inquiries) &nbsp; **Columns:** `id, status, category, message, created, last_reply_time, student_read_flg`

_Example:_

![no reply cs](https://i.gyazo.com/f749ecc6d0783c063e0d21b79f012e08.png)

> **Controller Name:** `CsController/history_detail` &nbsp; **Routes:** `/cs/history_detail`

> **Table Name:** [inquiries](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-%28A-to-M%29/#inquiries) &nbsp; **Columns:** `inquiries.id, inquiries.user_id, inquiries.category`

</a>

<br />

[Back to TOP ](#cs-top)

***

