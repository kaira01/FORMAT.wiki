---

<a name="top">

## LINKS 

1. [Nickname Change](#nickname)

1. [Member Information Change Inquiry](#cs)

</a>

---

<a name="nickname">

## 1. Nickname Change 

For users wanting to change their current nickname with a new one, they will have to initially contact **NativeCamp** inquiry page. 

<img src="https://gyazo.com/6ab29cf67e1d55d82bc4b6bc077c9682.png" alt="nickname change" width=640 height=300 />

</a>


*** 

<a name="cs">

## 2. Member Information Change Inquiry

NativeCamp members support center link redirects the users here. An error message `Please enter the details of your inquiry." ("お問い合わせ内容を入力して下さい。")` is returned by the system when the textarea is empty. 

![cs page for nickname change](https://gyazo.com/a7b4e06a51bbc2518813203f76693bb7.png)

***

**Confirm and Send Inquiry**

![confirm](https://gyazo.com/bc3cc3809f908f2bd398dc4166e0bc55.png)

> **Controller Name:** `CsController/confirm` &nbsp; **Routes:** `/cs/confirm/*`

***

**Complete Inquiry**

![complete](https://gyazo.com/40fa0f9ff0064b91d68a5f874a3ac41c.png)

> **Controller Name:** `CsController/complete` &nbsp; **Routes:** `/cs/complete`


***

**Inquiry History**

Updates of the submitted inquiry is placed here, allowing users to submit replies if needed to. 

![Inquiry history](https://gyazo.com/f97c5d093cd63070ec454af1d710f93b.png)

> **Controller Name:** `CsController/history` &nbsp; **Routes:** `/cs/history`

> **Table Name:** [inquiries](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-%28A-to-M%29/#inquiries) &nbsp; **Columns:** `id, status, category, message, created, last_reply_time, student_read_flg`

***

**Inquiry History Detail**

This [dialog box](https://gyazo.com/1faa91d6a0715850cffda8d6be07ed0f.png) opens when the user completes the inquiry.  Writing down a reply will create this kind of thread. 

![history detail](https://gyazo.com/2485c255a45002a849043f6a01938252.png)

> **Controller Name:** `CsController/history_detail` &nbsp; **Routes:** `/cs/history_detail` 

> **Table Name:** [inquiries](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-%28A-to-M%29/#inquiries) &nbsp; **Columns:** `inquiries.id, inquiries.user_id, inquiries.category`

***

</a>

<br />

[Back to TOP](#top)

***


