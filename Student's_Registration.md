***
<a name="back-to-top">

### Links  

1. [Create an Account](#create-an-account)

   - [Form Validation](#form)

   - [Error Messages](#error)

1. [User Information](#user-information)

   - [Form Validation](#form-user)

   - [Error Messages](#error-user)

1. [Free Trial Registration](#free-trial-registration)

   - [Form Validation](#form-free)

   - [Error Messages](#error-free)

1. [Notices](#notice)

</a>

***

<a name="create-an-account">

## 1. Create an Account 

This form requires users to fill in a valid **`mail address`** and **`password`** before proceeding to the next step. 
 
<img src="https://i.gyazo.com/cca24a9d162aaa40fd0cccb0f3776245.png" alt="create account" width=700 height=500 />

> **Controller Name:** `RegisterController/create_account` &nbsp; **Routes:**`/register`

> **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-%28N-to-Z%29/#users) &nbsp; **Columns:** `email, password, monthly_payment, api_token`

**Page Links**

- [Native Camp Terms of Use](https://github.com/kaira01/FORMAT/wiki/Student's_ToS,-Privacy-and-Maintenance#tos)

- [About Personal Information Handling](https://github.com/kaira01/FORMAT/wiki/Student's_ToS,-Privacy-and-Maintenance#privacy)

***

<a name="form">

**Form Validation**

1. **`email & e-mail address (for confirmation)textbox`** 

    1.1 Required: `YES` 

    1.2 State: `Editable` 

    1.3 Maxlength: `100` 

    1.4 Valid Format: `email@example.com` 

    1.5 Case Sensitive: `NO`

    1.6 Allow copy-paste of data: `YES`

    1.7 email and email confirm textbox must match 

    1.8 should check for existing account (email textbox ONLY)

    1.9 should display error messages for invalid, empty and incorrect input 

1. **`password & password (for confirmation) textbox`** 

    2.1 Required: `YES`

    2.2 State: `Editable`

    2.3 Case-sensitive: `NO`

    2.4 password and password_confirm textbox must match 

    2.5 Allow copy-paste of data: `YES`

    2.6 input mask: &bull;

    2.7 should display error messages for invalid, empty and incorrect input 

1. **`next button`** 

    3.1 Default State: `Enable`

    3.2 Shortcut Key: `None`

    3.3 Allow Duplicate Entries: `No`

    3.4 should redirect to the next page if all fields are correct  

1. **`links`**

    4.1  Allow opening to new tab: `YES`

    4.2 should follow consistency on mouseover

    4.3 should redirect to the right URL/ screen

</a>

***

<a name="error">

**Error Messages**

| Mail Address Conditions  |   Error Messages |
|---	 |---	|
|_empty/ incorrect format_ | "The format of email address is incorrect or contains invalid characters (double-byte characters cannot be set." ("メールアドレスの形式が正しくないか、使用できない文字が含まれています(全角文字などは設定できません)")|
|_invalid format_ | "Incorrect email address format or invalid character is entered." (Full-width characters cannot be entered). ("メールアドレスの形式が正しくないか、使用できない文字が含まれています(全角文字などは設定できません")|
|_existing account_| "The specified email address is already in use." ("指定されたメールアドレスは既に使用されています。") |
|_mail add and email add(confirm) does not match_| "Email address (for confirmation) does not match." ("メールアドレス（確認用）が一致しません。") |


| Password Conditions  |   Error Messages |
|---	 |---	|
|_empty_ | "Please enter your password." ("パスワードを入力してください。")|
|_password is < 8_ |"Please enter a password between 8 and 16 characters." ( "パスワードは8文字以上16文字以下で入力してください")|
|_password is > 16_ |"Password must be in 8 ～16 characters." ("パスワード確認は8文字以上16文字以下で入力してください。") |
|_contains special characters_ |"Please enter your password in half-width alphanumeric characters." ("パスワードは半角英数字で入力してください。") |
|_password(confirm) is empty_ |"Password (for confirmation) is a required item. Please enter. ("パスワード（確認用）は必須項目です。入力してください。")|
|_password and password(confirm) does not match_| "Passwords do not match." ("パスワードが一致しません。") |

</a>

</a>

***

<a name="user-information">

## 2. User Information 

If all fields are correct and there are no error warnings, the second step requires the users to input their desired **`nickname`**, **`birthdate`** and **`gender`** _(all are strongly required and still follows some formats)_. 

<img src="https://i.gyazo.com/9daa17eb2ef4c475d7a8fefb5aeb1b9e.png" alt="user information" width=700 height=500 />

> **Controller Name:** `RegisterController/profile_input` &nbsp;  **Routes:** `/register/user_info`

> **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-%28N-to-Z%29/#users) &nbsp; **Columns:** `id, nickname, birthday, gender`

**Page Links:** 

- [Terms of Service](https://github.com/kaira01/FORMAT/wiki/Student's_ToS,-Privacy-and-Maintenance#tos)

- [Handling of Personal Information](https://github.com/kaira01/FORMAT/wiki/Student's_ToS,-Privacy-and-Maintenance#privacy) 

***

<a name="form-user">

**Form Validation**

1. **`nickname textbox`** 

   1.1 Required: `YES`

   1.2 State: `Editable`

   1.3 Maxlength: `50`

   1.4 Allow Numbers and Letters: `YES`

   1.5 Allow Symbols: `NO`

   1.6 Allow copy-paste of data: `YES`

   1.7 should display error messages for invalid, empty and incorrect input 

1. **`birthday dropdowns (byear, bmonth and bday)`** 

   2.1 Required: `YES`

   2.2 State: `Editable`

   2.3 Allow Single Selection ONLY: `YES`

   2.4 should contain correct list of options 

   2.5 should have proper scrollbar implementation 

   2.6 should display an error message for empty fields 

1. **`gender radio buttons (male, woman and unspecified)`**

   3.1 Required: `YES` 
   
   3.2 State: `Editable`

   3.3 Allow un-select: `YES`

   3.4 Allow Single Selection ONLY: `YES`

1. **`next button`**

   4.1 Default State: `Enabled`

   4.2 Clickable: `YES`

   4.3 should redirect to the next page if all fields are correct 

1. **`links`**

    5.1  Allow opening to new tab: `YES`

    5.2 should follow consistency on mouseover

    5.3 should redirect to the right URL/ screen


</a>


*** 

<a name= "error-user">

**Error Messages**

|  Conditions  |   Error Messages |
|---	|---	|
|_nickname is empty_ | "Nickname is a required item."("ニックネームは必須項目です。") |
|_nickname contains special character/s_ |"Please enter half-width alphanumeric characters." ("半角英数字でご入力ください。") |
|_birthdate is empty_ | "Date of birth is a required item."("生年月日は必須項目です。") |

</a>

</a>

***

<a name="free-trial-registration">

## 3. Free Trial Registration

This page shows a 7-day free trial message for first time users. When they agree with all the presented guidelines, they can click the **next** button to start the trial. 

<img src="https://i.gyazo.com/142ec4793bbabfc43b8b4feb8b405a28.png" alt="user information" width=700 height=500 />

> **Controller Name:** `RegisterController/credit_form` &nbsp; **Routes:** `/register/credit`

***

In order to continue using **NativeCamp** and to enjoy more or all of its privileges, users have to enter their credit card information. 

<img src="https://i.gyazo.com/5d063c77403bc4bb5a2f01ea34ae2241.png" alt="credit card info" width=700 height=500 />

> **Controller Name:** `RegisterController/credit_form_process` &nbsp; **Routes:** `/register/credit`

> **Table Name:** [z_payment_full_logs](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-(N-to-Z)#z-paymentfull-logs) &nbsp; **Columns:** `cardnumber, expyy, expmm` 
 
**Page Links:** 

-  [Terms and Conditions](https://github.com/kaira01/FORMAT/wiki/Student's_ToS,-Privacy-and-Maintenance#tos)  

-  [Personal Information Protection Policy](https://github.com/kaira01/FORMAT/wiki/Student's_ToS,-Privacy-and-Maintenance#privacy) 

-  [Why enter credit card information](https://i.gyazo.com/8f1b8184dbdaab3d4f0222f1c5ec6991.png)

**Tooltip and Checkbox:**

- - [x] **I agree** ( by clicking this, the user can continue on the next page and can avail of 7 days free trial. 

<a name="tooltip1">

- :closed_lock_with_key: [Information is protected](#tooltip1/ "We are protecting personal information with SSL encryption technology. Your entry will be sent securely through the encryption process. ※ There is no concern that a third party can steal the information.") (hovering on this link opens the value of the tooltip.)

</a>

*** 

<a name="form-free">

**Form Validation**

1. **`next button`**

   1.1 Default State: `Enabled`

   1.2 Clickable: `YES`

   1.3 should open a form for entering credit card information 

1. **`return button`** 

   2.1 Default State: `Enabled`

   2.2 Clickable: `YES`

   2.3 should return the page to its initial view 

**

1. **`credit card number textbox`** 

   1.1 Required: `YES`

   1.2 State: `Editable`

   1.3 Allow copy-paste of data: `YES`

   1.4 should display error messages for invalid, incorrect and empty input 
    
1. **`dropdowns (expiration date and month)`**

   2.1 Required: `YES`

   2.2 State: `Editable`

   2.3 Allow single selection ONLY: `YES`

   2.4 should display an error message for empty fields 

1. **`credit card name textbox`**

   3.1 Required: `YES`

   3.2 State: `Editable`

   3.3 Accepts copy-paste of data: `YES`

   3.4 should display error message for invalid, incorrect and empty input 

1. **`checkbox`** 

   4.1 Required: `YES`

   4.2 State: `Editable`

   4.3 Allow un-select: `YES`

   4.4 should display an error message if not clicked 

1. **`Register for a free 7 day trial button`**

   5.1 Default State: `Enabled`

   5.2 Clickable: `YES`

   5.3 should redirect to the next page if all fields are correct 

1. **`links`**

    6.1  Allow opening to new tab: `YES`

    6.2 should follow consistency on mouseover

    6.3 should redirect to the right URL/ screen

</a>

***

<a name="error-free">

**Error Messages**

|  Conditions  |   Error Messages |
|---	|---	|
|_empty credit card number_ | "Please enter "card number." ("「カード番号」を入力してください。") |
|_invalid credit card number_ |" Please input "Card number" correctly." ("「カード番号」を正しく入力してください。") |
|_no selected EXPIRATION date MONTH_ | "Please enter "expiration date (month)." ("「有効期限(月)」を入力してください。")|
|_no selected YEAR_ | "Please enter "expiration date (year)." ("「有効期限(年)」を入力してください。")|
|_no selected EXPIRATION date MONTH and Year_ | "Please enter "expiration date (year)." ("「有効期限(年)」を入力してください。")|
|_credit card name is incorrect / empty/ has special chars_ | "Card name incorrect Please enter the name written on the credit card in single-byte alphabets."("カード名義が正しくありません　クレジットカードに記載されている名前を半角英字で入力してください。") |


</a>


***

Once all the stages are successfully completed, these welcome messages will soon follow.  

![notice to user](https://gyazo.com/684a6f202420856e08a9936df75a435e.png )  
> **Controller Name:** `RegisterController/notice_to_user` 


Users will be ask to answer few questions. This is when the [Questionnaire](https://github.com/kaira01/FORMAT/wiki/Student's_Questionnaire_and_Pop_-up_Modals) comes next. 


![registration complete](https://i.gyazo.com/207a4bf7e443a76fe2cd365532e5b2cd.png)
> **Controller Name:** `RegisterController/complete` 


***

<a name="notice">

## 4. Notices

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
