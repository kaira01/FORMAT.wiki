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

![login page](https://i.gyazo.com/55c90413139eee2babaeb59032569760.png)

<br>

> **Controller Name:** `LoginController`

> **Routes:** `/login`


           
<br>

_<li>Follows are some important conditions and their corresponding display messages which are all important to gain a successful entry.</li>_ 

| Mail address Conditions  |   Display Messages |
|---	|---	|
|_address is empty_ | "Please fill out this field." |
|_address is incomplete /inexisting /wrong format_ |"There is an error in the email address or password") |

| Password Conditions  |   Display Messages |
|---	|---	|
|_password is empty_ | "Please fill out this field." |
|_password is wrong / incorrect_ |"There is an error in the email address or password" |

<br>

 - [x] **login automatically from now** on allows the system to remember the user's credentials whereas it won't do anything when it's not ticked. 

<br>

</a>


***

<a name="forgotten-passwords">

## Forgot Password

_<li>For users who forgot their passwords, a link is provided which will be directed in here</li>_
![forgot password](https://i.gyazo.com/24e9631f7a661c9ced59a431680bb24d.png)
> **Controller Name:** `ForgotController`

> **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#users) &nbsp;&nbsp;&nbsp; **Column:** `id`


<br>

| Conditions  |   Display Messages |
|---	|---	|
|_mail address format is incorrect_ | "The format of the e-mail address is incorrect or contains invalid characters." |
|_inexisting account_ |"The account was not found in the information entered. Please check again.") |

<br>

_<li>By clicking the **send** button, users will proceed to the forgot/sent page.</li>_ 
![forgot sent](https://i.gyazo.com/019d67d8430e35cf7734e5961cb2eebc.png)
> **Controller Name:** `ForgotController/sent`

<br>

_<li>An activation link is sent on the enrolled email address of users which they need to click to continue with the next step. Clicking the link will proceeds the user to a new page in which a new password is required.</li>_
![forgot change pass](https://i.gyazo.com/bed9da58e71bf157bf1e9c9015d74832.png)


<br>

_<li>Should mistakes occur, the system displays this page:</li>_
![forgot activate](https://i.gyazo.com/4d128619af31a6befdcaf2c850968196.png)
> **Controller Name:** `ForgotController/activated`

> **Routes:** `/forgot/activate/:code`

<br>

_<li>If successful, the user retrieves his/her account with a new password.</li>_
![forgot complete](https://i.gyazo.com/675f4fdf795431674749d421a1dd6890.png)
> **Controller Name:** `ForgotController/complete`

<br>

</a>


***

<a name="forgot-mail">

## Forgot Mail Address

When users forgot their mail address, clicking the **※ If you have forgotten your e-mail address, please contact us from here.** link will proceed them here: 

![cs](https://i.gyazo.com/550958e03296dae1b128be147f26968b.png)

> **Controller Name:** `CsController`

> **Routes:** `/cs/*`


_<sup>(This is the CS page where they can find some of their concerns and address them to the **NativeCamp** Management Support Team)</sup>_

Clicking any of the links will direct the users to a new page which will prompt them to write their concerns. _(Refer to the example below)_

![member inquiry](https://i.gyazo.com/257028a0b7ff48d19d546052b3232927.png)

> **Controller Name:** `CsController`

> **Routes:** `/cs/*`

&nbsp; &nbsp; _<sup>(This page will show up when the <u>About registration</u> link is click.)</sup>_

Learn more about CS/ Inquiry [here](https://github.com/kaira01/FORMAT/wiki/CS-(Inquiry)). 

</a>

[Back to TOP](#login-top)

***




