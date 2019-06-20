***
<a name="back-to-top">

## LINKS 

[1. Create an Account](#create-an-account)

[2. User Information](#user-information)

[3. Free Trial Registration](#free-trial-registration)

[4. Notices](#notice)

</a>

***


#  STUDENT'S REGISTRATION

New users are highly advised to register and have a **NativeCamp** account. Registering allows them to login the next time they will use the program. The registration consists of three (3) important steps:

a. Create an Account 

b. User Information 

c. Free Trial Registration 

Completing these stages (without any issues or mistakes) will make a new user an official **NC** student. 

<br />

<a name="create-an-account">

## Create an Account 

- The initial step in having a **NativeCamp** account is to fill up the necessary details on the 'create an account' form. [Native Camp Terms of Use](https://gyazo.com/b7cb8fed5933fd3faacd90eadfac52c3.png) &nbsp; AND &nbsp; [About Personal Information Handling](https://gyazo.com/6bce0290700cc4cfb745673221525370.png) 
 
<br />

<img src="https://i.gyazo.com/cca24a9d162aaa40fd0cccb0f3776245.png" alt="create account" width=700 height=500 />

> **Controller Name:** `RegisterController/create_account` &nbsp; **Routes:** `/register`

>  **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables#users) &nbsp; **Columns:** `email, password`

<br />

| Mail Address Conditions  |   Display Messages |
|---	 |---	|
|_empty_ | "The format of email address is incorrect or contains invalid characters (double-byte characters cannot be set." ("メールアドレスの形式が正しくないか、使用できない文字が含まれています(全角文字などは設定できません)")|
|_invalid format_ | "Incorrect email address format or invalid character is entered." (Full-width characters cannot be entered). ("メールアドレスの形式が正しくないか、使用できない文字が含まれています(全角文字などは設定できません")|
|_existing account_| "The specified email address is already in use." ("指定されたメールアドレスは既に使用されています。") |
|_mail add and email add(confirm) does not match_| "Email address (for confirmation) does not match." ("メールアドレス（確認用）が一致しません。") |


| Password Conditions  |   Display Messages |
|---	 |---	|
|_empty_ | "Please enter your password." ("パスワードを入力してください。")|
|_password is < 8_ |"Please enter a password between 8 and 16 characters." ( "パスワードは8文字以上16文字以下で入力してください")|
|_password is > 16_ |"Password must be in 8 ～16 characters." ("パスワード確認は8文字以上16文字以下で入力してください。") |
|_contains special characters_ |"Please enter your password in half-width alphanumeric characters." ("パスワードは半角英数字で入力してください。") |
|_password(confirm) is empty_ |"Password (for confirmation) is a required item. Please enter. ("パスワード（確認用）は必須項目です。入力してください。")|
|_password and password(confirm) does not match_| "Passwords do not match." ("パスワードが一致しません。") |

</a>

<br />

***
***

<br />

<a name="user-information">

## User Information 

- Following that, the second step requires the users to input their desired nickname, birthdate and gender (all are strongly required and still follows some formats). &nbsp; [Terms of Service](https://gyazo.com/b7cb8fed5933fd3faacd90eadfac52c3.png) &nbsp; AND &nbsp; [Handling of Personal Information](https://gyazo.com/6bce0290700cc4cfb745673221525370.png) 

- By default, the value of the gender radio button is male. 

<img src="https://i.gyazo.com/9daa17eb2ef4c475d7a8fefb5aeb1b9e.png" alt="user information" width=700 height=500 />

<br />

> **Controller Name:** `RegisterController/profile_input` &nbsp;  **Routes:** `/register/user_info`

> **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables#users) &nbsp; **Columns:** `nickname, birthday, gender`

<br />

|  Conditions  |   Display Messages |
|---	|---	|
|_nickname is empty_ | "Nickname is a required item."("ニックネームは必須項目です。") |
|_nickname contains special character/s_ |"Please enter half-width alphanumeric characters." ("半角英数字でご入力ください。") |
|_birthdate is empty_ | "Date of birth is a required item."("生年月日は必須項目です。") |

</a>

<br />

***
***

<br />

<a name="free-trial-registration">

## Free Trial Registration

- This page shows a 7-day free trial message for first time users. When they agree with all the presented guidelines, they can click the **next** button to start the trial. [Terms of Use](https://gyazo.com/b7cb8fed5933fd3faacd90eadfac52c3.png) 

<img src="https://i.gyazo.com/142ec4793bbabfc43b8b4feb8b405a28.png" alt="user information" width=700 height=500 />

> **Controller Name:** `RegisterController/credit_form` &nbsp; **Routes:** `/register/credit`

<br />

- In order to continue using **NativeCamp** and to enjoy more or all of its privileges, users have to enter their credit card information. 

- Since this page contains important and sensitive details, conditions are set that will guide users and will give them insight to prevent any mistakes. [Terms and Conditions](https://gyazo.com/b7cb8fed5933fd3faacd90eadfac52c3.png) &nbsp; AND &nbsp;[Personal Information Protection Policy](https://gyazo.com/6bce0290700cc4cfb745673221525370.png) 

![Credit Card Information](https://i.gyazo.com/5d063c77403bc4bb5a2f01ea34ae2241.png)

> **Controller Name:** `RegisterController/credit_form_process` &nbsp; **Routes:** `/register/credit`

> **Table Name:** [z_payment_full_logs](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables#z-paymentfull-logs) &nbsp; **Columns:** `cardnumber, expyy, expmm` 

> **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables#users) &nbsp; **Columns:** `email, id, hash16` 

<br />

|  Conditions  |   Display Messages |
|---	|---	|
|_empty credit card number_ | "Please enter "card number." ("「カード番号」を入力してください。") |
|_invalid credit card number_ |" Please input "Card number" correctly." ("「カード番号」を正しく入力してください。") |
|_no selected EXPIRATION date MONTH_ | "Please enter "expiration date (month)." ("「有効期限(月)」を入力してください。")|
|_no selected YEAR_ | "Please enter "expiration date (year)." ("「有効期限(年)」を入力してください。")|
|_no selected EXPIRATION date MONTH and Year_ | "Please enter "expiration date (year)." ("「有効期限(年)」を入力してください。")|
|_credit card name is incorrect / empty/ has special chars_ | "Card name incorrect Please enter the name written on the credit card in single-byte alphabets."("カード名義が正しくありません　クレジットカードに記載されている名前を半角英字で入力してください。") |

<br />

***

<a name="tooltip1">

:closed_lock_with_key: [Information is protected](#tooltip1/ "We are protecting personal information with SSL encryption technology. Your entry will be sent securely through the encryption process. ※ There is no concern that a third party can steal the information.") (hovering on this link opens the value of the tooltip.)

</a>

- [x] **I agree** ( by ticking this, the user can continue on the next page and can avail of 7 days free trial. For those who are unsure why placing credit card information is important, a link that states [Why enter credit card information](https://i.gyazo.com/8f1b8184dbdaab3d4f0222f1c5ec6991.png) is displayed which will at least give some ideas.)

***

<br />

- Once all the stages are successfully completed, these welcome messages will soon follow.  

![notice to user](https://gyazo.com/684a6f202420856e08a9936df75a435e.png )  
> **Controller Name:** `RegisterController/notice_to_user` 

<br />

- Users will be ask to answer few questions. This is when the [Questionnaire](https://github.com/kaira01/FORMAT/wiki/Student's-Questionnaire-and-Pop-up-Modals#questionnaire) comes next. 

<br />

![registration complete](https://i.gyazo.com/207a4bf7e443a76fe2cd365532e5b2cd.png)
> **Controller Name:** `RegisterController/complete` 

<br />

***
***

<br />

</a>

<a name="notice">

## Notices

To give users a brief idea of what to expect and how NC works, these notices will pop up on the screen. 

<img src="https://gyazo.com/b6072c75baf46f43306446f7510c8400.png" align=left width=450 />

<br />
<br />
<br />

:arrow_forward: _Bonus coins are awarded for first-time users which they can use for booking a lesson. Clicking the **"ok"** button proceeds the user to the next notice._

<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />


<img src="https://gyazo.com/7848ba7a373739bad97ef0a5e8807795.png" align=left width=450 />

<br />
<br />
<br />

:arrow_forward: _This is the introductory message for the first-time users. It also explains the process through a short comic strip, so users will gain insight on how **NC** works._

<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />


</a>

[Back to TOP](#back-to-top)

***
