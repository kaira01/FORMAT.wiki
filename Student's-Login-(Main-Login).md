***
<a name="login-top">

## LINKS 

[1. Main Login](#main-login)

[2. Forgot Password](#forgotten-passwords)

[3. Forgot Mail Address](#forgot-mail)

</a>

***

# STUDENT'S LOGIN

<a name="main-login">

## a. Main Login

This is the main login page form which will ask a user for a registered mail address and password before having an access to **NC**. Conditions are set (same as the registration page) which will display messages when errors occur.

![login page](https://gyazo.com/880ad52300ecae86402eb57fc867357b.png)

<br />

> **Controller Name:** `LoginController`

> **Routes:** `/login`
           
<br />

_<li>Follows are some important conditions and their corresponding display messages which are all important to gain a successful entry.</li>_ 

| Mail address (メールアドレス) Conditions  |   Display Messages |
|---	|---	|
|_address is empty_ | "Please fill out this field." |
|_address is incomplete /inexisting /wrong format_ |"There is an error in the email address or password") |

| Password (パスワード) Conditions  |   Display Messages |
|---	|---	|
|_password is empty_ | "Please fill out this field." |
|_password is wrong / incorrect_ |"There is an error in the email address or password" |

<br />

 - [x] **login automatically from now** on allows the system to remember the user's credentials whereas it won't do anything when it's not ticked. 

<br />

</a>


***

<a name="forgotten-passwords">

## Forgot Password

_<li>For users who forgot their passwords, a link is provided which will be directed in here</li>_
![forgot password](https://i.gyazo.com/8d72ce5c57deac4dd9b856645ae7c4b3.png)
> **Controller Name:** `ForgotController`

> **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#users) &nbsp;&nbsp;&nbsp; **Column:** `id`


<br />

| Conditions  |   Display Messages |
|---	|---	|
|_mail address format is incorrect_ | "The format of the email address is incorrect or contains invalid characters (double-byte characters can not be set)." ("メールアドレスの形式が正しくないか、使用できない文字が含まれています(全角文字などは設定できません)") |
|_inexisting account_ |"The account was not found in the information entered. Please check again.") ("入力された情報ではアカウントが見つかりませんでした。再度、お確かめ下さい。") |

<br />

_<li>By clicking the **send** button, users will proceed to the forgot/sent page.</li>_ 
![forgot sent](https://i.gyazo.com/6f1695ba272b8f424ed469b20d40e7f4.png)
> **Controller Name:** `ForgotController/sent`

<br />

_<li>An activation link is sent on the enrolled email address of users which they need to click to continue with the next step. Clicking the link will proceeds the user to a new page in which a new password is required.</li>_
![forgot change pass](https://i.gyazo.com/caa2d2e30e753f3b05028de5f9e3adef.png)


<br />

_<li>Should mistakes occur, the system displays this page along with the corresponding error messages:</li>_
![forgot activate](https://gyazo.com/76bf75994ba900c2d4b93210bba18c38.png)

| Password (パスワード) Conditions  |   Display Messages |
|---	|---	|
|_password is empty_ | "Please fill out this field." |
|_password has 8 or less characters_ |"Please enter a password between 8 and 16 characters." ("パスワードは8文字以上16文字以下で入力してください。") |
|_password (confirmation) has 8 or less characters_ |"Please enter a password confirmation using 8 to 16 characters." ("パスワード確認は8文字以上16文字以下で入力してください。")|
|_password contains special characters_ | "Please enter your password in half-width alphanumeric characters. " ("パスワードは半角英数字で入力してください。") |
|_password (confirmation) contains special characters_ | "Please enter your password confirmation in single-byte alphanumeric characters. "("パスワード確認は半角英数字で入力してください。") |
|_both password fields didn't match_ | "Passwords do not match." ("パスワードが一致しません。") |

<br />

_<li>If successful, the user retrieves his/her account with a new password.</li>_
![forgot complete](https://gyazo.com/13859a369b7e9f79d7bbf76c897c5097.png)
> **Controller Name:** `ForgotController/complete`

<br />

</a>


***

<a name="forgot-mail">

## Forgot Mail Address

When users forgot their mail address, clicking the **※ If you have forgotten your e-mail address, please contact us from here.** link will proceed them here: 

![cs](https://i.gyazo.com/1de369ecbec68bfc66a2d3a0bdae824d.png)

> **Controller Name:** `CsController`

> **Routes:** `/cs/*`

Clicking any of the links will direct the users to a new page which will prompt them to write their concerns. _(Refer to the example below)_

![member inquiry](https://i.gyazo.com/f3d0b7e62fb319a4eed531b504dc3b6c.png)

> **Controller Name:** `CsController`

> **Routes:** `/cs/*`

<br />

Check out the [CS/ Inquiry](https://github.com/kaira01/FORMAT/wiki/CS-(Inquiry)) for more information on how the Inquiry page works. 

</a>

[Back to TOP](#login-top)

***




