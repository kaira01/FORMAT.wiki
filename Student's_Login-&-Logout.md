***
<a name="login-top">

## LINKS 

1. [Main Login Page](#main-login)
    
    - [Form Validation](#form)

    - [Error Messages](#error)
   
1. [Forgot Password](#forgotten-passwords) 

    - [Form Validation](#form-pass)

    - [Error Messages](#error-pass)

1. [Forgot Mail Address](#forgot-mail)

    - [Form Validation](#form-email)

1. [Set Timezone](#set-timezone)

    - [Form Validation](#form-set)

1. [Logout](#logout)


</a>

***

# STUDENT'S LOGIN & LOG-OUT

<a name="main-login">

## 1. Main Login Page 

This is the main login page form which will ask a user for a registered mail address and password before having an access to their **NC** accounts. 

![login page](https://gyazo.com/880ad52300ecae86402eb57fc867357b.png)

> **Controller Name:** `LoginController` &nbsp; **Routes:** `/login`

**Buttons and Features**

- **7 days free trial is here** button will direct a user to the [Registration Page.](https://github.com/kaira01/FORMAT/wiki/Student's_Registration)

- - [x] **login automatically from now** on allows the system to remember the user's credentials whereas it won't do anything when it's not ticked. 

- [App Store](https://gyazo.com/b6a99ff4df0e3462a1c6f67be3779791.png)

- [Google PlayStore](https://gyazo.com/eec03d7986fb1bb4815fbd4c7d4c2283.png)

***
<a name="form">

**Form Validation**

1. **`mail address textbox`**

   1.1 Required: `YES`

   1.2 State: `Editable`

   1.3 Maxlength: `100`

   1.4 Valid format: `email@example.com`

   1.5 Allow copy-paste of data: `YES`

   1.6 Case sensitive: `NO` 

   1.7 should display error messages for invalid, incorrect and empty input 

1. **`password textbox`** 

   2.1 Required: `YES`

   2.2 State: `Editable`

   2.3 Input Mask: &bull;

   2.4 should display error messages for invalid, incorrect and empty input

1. **`Buttons`** 

   3.1 Default State: `Enabled`

   3.2 Clickable: `YES`

   3.3 Allow 'Enter' shortcut key: `YES` (for login button ONLY)

   3.4 should direct to the right pages 

   3.5 Allow opening to new tab: `YES` (for app store and google play buttons ONLY)

   3.6 should display error messages for incorrect, empty and invalid input (for login button ONLY)

1. **`checkbox`** 

   4.1 Required: `NO`

   4.2 State: `Editable`

   4.3 Allow un-select: `YES`

1. **`links`** 

   5.1 Allow opening to new tab: `NO`

   5.2 should follow consistency on mouseover 

   5.3 should direct to the right URL/ screen

</a>

*** 
<a name="error">

**Error Messages**

| Mail address Conditions  |   Error Messages |
|---	|---	|
|_address is empty_ | "Please fill out this field." |
|_address is incomplete /inexisting /wrong format_ |"There is an error in the email address or password") |

| Password Conditions  |   Display Messages |
|---	|---	|
|_password is empty_ | "Please fill out this field." |
|_password is wrong / incorrect_ |"There is an error in the email address or password" |

</a>

</a>

***

<a name="forgotten-passwords">

## 2. Forgot Password

This feature follows some steps to ensure that users can have their account with the newly chosen password. 

![forgot password](https://i.gyazo.com/8d72ce5c57deac4dd9b856645ae7c4b3.png)

> **Controller Name:** `ForgotController`

***

After following the process, this message will display next 

![forgot sent](https://i.gyazo.com/6f1695ba272b8f424ed469b20d40e7f4.png)

> **Controller Name:** `ForgotController/sent`

***

An activation link is sent on the enrolled email address of users which needs to be click in order to proceed to the next step.

![forgot change pass](https://i.gyazo.com/caa2d2e30e753f3b05028de5f9e3adef.png)

> **Controller Name:** `ForgotController/activate` &nbsp; **Routes:** `/forgot/activate/:code`

> **Table Name:** [users_email_confirms](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-%28N-to-Z%29/#email-confirm) &nbsp; **Columns:** `id, user_id`

***

**Complete the Process**

![forgot complete](https://gyazo.com/13859a369b7e9f79d7bbf76c897c5097.png)

> **Controller Name:** `ForgotController/complete`

***

<a name="form-pass">

**Form Validation**

1. **`mail address textbox`**

    1.1 Required: `YES`

    1.2 State: `Editable`

    1.3 Valid format: `email@example.com`

    1.4 Case sensitive: `NO`

    1.5 Allow copy-paste of data: `YES`

1. **`password and password (for confirmation) textbox`** 

    2.1 Required: `YES`

    2.2 State: `Editable`

    2.3 Maxlength: `16` | Minlength: `8`

    2.4 Case Sensitive: `NO`

    2.5 password and password_confirm textbox must match 

    2.6  input mask: &bull; 

1. **`buttons`** 

    3.1 Default State: `Enabled` 

    3.2 Clickable: `YES`

    3.3 Allow shortcut key: `NO`

    3.4 should direct to the right pages 

    3.5 should display error messages for invalid, incorrect and empty input (for save button ONLY)

1. **`links`**

    4.1 Allow opening to new tab: `NO`

    4.2 should follow consistency on mouseover 

    4.3 should direct to the right URL/ screen

</a>

*** 
<a name="error-pass">

**Error Messages** 

| Conditions  | Error Messages |
|---	|---	|
|_mail address format is incorrect_ | "The format of the email address is incorrect or contains invalid characters (double-byte characters can not be set)." ("メールアドレスの形式が正しくないか、使用できない文字が含まれています(全角文字などは設定できません)") |
|_inexisting account_ |"The account was not found in the information entered. Please check again.") ("入力された情報ではアカウントが見つかりませんでした。再度、お確かめ下さい。") |
|_password is empty_ | "Please fill out this field." |
|_password has 8 or less characters_ |"Please enter a password between 8 and 16 characters." ("パスワードは8文字以上16文字以下で入力してください。") |
|_password (confirmation) has 8 or less characters_ |"Please enter a password confirmation using 8 to 16 characters." ("パスワード確認は8文字以上16文字以下で入力してください。")|
|_password contains special characters_ | "Please enter your password in half-width alphanumeric characters. " ("パスワードは半角英数字で入力してください。") |
|_password (confirmation) contains special characters_ | "Please enter your password confirmation in single-byte alphanumeric characters. "("パスワード確認は半角英数字で入力してください。") |
|_both password fields didn't match_ | "Passwords do not match." ("パスワードが一致しません。") |

</a>

</a>

***

<a name="forgot-mail">

## 3. Forgot Mail Address

Clicking the **※ If you have forgotten your e-mail address, please contact us from here.** link will open the cs page. Choosing any of the links will direct the users to a new page which will prompt them to write their concerns. [Example: About registration](https://i.gyazo.com/f3d0b7e62fb319a4eed531b504dc3b6c.png).  

![cs](https://i.gyazo.com/1de369ecbec68bfc66a2d3a0bdae824d.png)

> **Controller Name:** `CsController`  **Routes:** `/cs/*`

***
<a name="form-email">

**Form Validation**

1. **`links`**

   1.1 Allow opening to new tab: `NO`

   1.2 should follow consistency on mouseover 

   1.3 should direct to the right URL/ screen

1. **`button`** 

   2.1 Default State: `Enabled`

   2.2 Clickable: `YES`

   2.3 Allow shortcut key: `NO`

   2.4 should direct to the right pages

   2.5 Allow opening to new tab: `YES`

</a>

</a>

***
<a name="set-timezone">

## 4. Set Timezone

Before users can access their dashboard, they will be required to setup their timezone first. 

<img src="https://gyazo.com/e6cdac43ca071e02a82e8e199c83e6f0.png" alt="set timezone" width=450 />

Confirming with the timezone sets up this display message next: 

<img src="https://gyazo.com/14902dfc94fd479c681684b8643a5594.png" alt="success" width=450 />

***

<a name="form-set">

**Form Validation**

1. **`dropdown`** 

   1.1 Required: `YES`

   1.2 Allow single selection ONLY: `YES`

   1.3 Allow Typing: `NO`

   1.4 should have proper scrollbar implementation

   1.5 should have proper implementation of auto-suggestion on type 

1. **`buttons`**
   
   2.1 Default State: `Enabled`

   2.2 Clickable: `YES`

   2.3 should function accordingly based on the label description (ex. set button sets the selected timezone)

</a>

***

<a name="logout">

## 5. Logout 

By clicking the **'Other'** tab and choosing logout, users can log out of their account and will head back to the [main login page](https://github.com/kaira01/FORMAT/wiki/Student%27s_Login-%26-Logout/#main-login). 

[![Image from Gyazo](https://i.gyazo.com/c140bc74a50d693587bbb252645493bf.gif)](https://gyazo.com/c140bc74a50d693587bbb252645493bf)

> **Controller Name:** `LoginController/logout`  **Routes:** `/logout`

</a>

<br />

[Back to TOP](#login-top)

***
