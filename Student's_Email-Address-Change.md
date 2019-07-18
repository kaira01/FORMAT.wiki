***
<a name="TOP">

## LINKS 

1. [E-mail Address Change](#email-change)

   - [Form Validation](#form)

   - [Error Messages](#error)

</a>

***

<a name="email-change">

## 1. E-mail Address Change

This page allows a user to change his/her old email address to a new non-existing one. 

![Email address change](https://gyazo.com/1d76eabd335c766199955cb9ff5cc1d7.png) 

> **Controller Name:** `AccountController/changeEmail` &nbsp; **Routes:** `/account/change-email`

> **Table Name:** [users_email_confirms](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#email-confirm) **Columns:** `user_id, hash`  


***

**Change Email Complete**

![change add complete](https://gyazo.com/13477d421583c89cae34bb083c8f6736.png)

> **Controller Name:** `AccountController/changeEmailComplete `&nbsp; **Routes:** `/account/change-email/complete`


***

**Page Links**

 - [Native Camp Members Support Center](https://github.com/kaira01/FORMAT/wiki/Student's_CS-(Inquiry)-Page#inquiries)

 - [Questions](https://github.com/kaira01/FORMAT/wiki/Student's_CS-(Inquiry)-Page#inquiries)

<a name="form">

**Form Validation**

1. **`textboxes`** 

   1.1 Required: `YES`

   1.2 State: `Editable`

   1.3 Maxlength: `100`

   1.4 Valid Format: `email@example.com`

   1.5 Case Sensitive: `NO`

   1.6 Allow copy-paste of data: `YES`

   1.7 email and email confirm textbox must match

   1.8 should check for existing account (email textbox ONLY)
  
   1.9 should display error messages for invalid, empty and incorrect input
   
1. **`buttons`** 

    2.1 Default State: `Enabled`

    2.2 Clickable: `YES`

    2.3 Allow shortcut key: `YES`

    2.4 should redirect to the right pages 

    2.5 should display messages appropriate for the condition/s 

1. **`links`** 

    3.1 Allow opening to new tab: `NO`

    3.2 should follow consistency on mouseover

    3.3 should redirect to the right URL/ screen

***

- If the user completes the process (and there are no error warnings at all), a display message is printed. `"An email has been sent to the new address.The change is complete when you access from the URL described in the email." ("新しいアドレス宛にメールを送信しました。メール内に記載されたURLからアクセスしていただくと変更が完了となります。")`

- Clicking the e-mail address authentication URL on their email address will redirect them here. Unless the link is clicked and the process is completed, the registered email will remain. 

- **Additional Note:** For added security protection, the authentication email expires within an hour. Performing changes onward will do nothing, so repetition of the whole process is very likely.


</a>

***

<a name="error">

**Error Messages** 

|Conditions| Error Messages |
|:---:|--- |
|_empty fields_| "Please fill out this field"|
|_existing new mail address and re-enter new email add_|"The entered email address can not be used. If you have any questions please contact us. Your new email address is incorrect. The specified email address is already in use." ("入力されたメールアドレスは使用できません。ご不明点はお問い合わせよりご連絡ください。新しいメールアドレスが違います。The specified email address is already in use")|
|_current email address is used_| "The specified email address is already in use. Contact us via e-mail if you have any questions. ("ご不明点はお問い合わせよりご連絡ください。)"|
|_lack an '@' operator_|"Please include an '@' in the email address. `<value>` is missing an '@'"|
|_contains special characters_| "Please enter a part followed by 'a'. `<value>` is incomplete"|
|_mismatch fields_|"Your new email address is incorrect." ("新しいメールアドレスが違います。")|

</a>

</a>

<br />

[Back to TOP](#top)

***
