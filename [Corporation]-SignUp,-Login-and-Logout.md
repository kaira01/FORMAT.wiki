```
this signup process is manually configured on the Admin Page; check how a corporate representative signs in using an account of his/ her own


```
*** 
<a name="top">

## LINKS 

1. [Corporation Registration](#register)
1. [Corporation Login](#login)
   * [Special Login](#special)
1. [Forgot Password](#forgot)
1. [Corporation Logout](#logout)

</a>

*** 

<a name="register">

## 1. Registration/ SignUp 

Corporate representatives can be registered by an Admin. Their next settlement date would be the **`first day of next month`**. After successful registration, representative can login.  

**Controller Name:** `CorporateRegistrationController/register` &nbsp; **Routes:** `/admin/corporate-registration/register`

![corporate registration](https://gyazo.com/fee527c2bfdab09d5a402897d0e91368.png)  

</a>

***

<a name="login">

## 2. Login

Main login page of corporate representative. Default language is in **`Japanese`**.

* For errors in email address or password, the error message is **`"There is an error in the login ID and password. (ログインID,パスワードに誤りがあります。)"`**
* Ticking the Remember Login Information checkbox saves representative credentials

***

**Controller Name:** `CorporationController/login` &nbsp; **Routes:** `/corporation/login`

![corporation login](https://gyazo.com/88f28e6f31d62d2dec11b50d3566868e.png)

*** 

<a name="special">

> ### 2.1 Special Login 

Admins can login on this page where they can have an access on the corporate representative page. 

|Possible Scenarios|Expected Output|
|:---:|:---:|
|_if address is not a corporate address_|redirect to **`/corporation/login`**|
|_if management login detail is not Admin_| return error message: **`"Login ID or password is incorrect"`** |
|_no corporate data_|return error message: **`"Corporate email does not exist or disabled"`** |

**Controller Name:** `CorporationController/sl` &nbsp; **Routes:** `/corporation/login/sl` 

![special login screenshot](https://gyazo.com/d6c73e25962b177564cd138c65215e1e.png)

</a>

***

<a name="forgot">

## 3. Forgot Password 

To gain login access again, a valid and registered email address is required. 

**Controller Name:** `CorporationController/forgot` &nbsp; **Routes:** `/corporation/forgot`

![forgot password](https://gyazo.com/1028f8afd86e8210c7dc9b36901febe6.png)

*** 

_Success Scenario_

> Description: Representative enters existing, valid and correct email address 

![success scenario](https://gyazo.com/6098b8bc86b59763b5d014007a17ced3.png)

*** 

_Fail Scenario_

> Description: Representative enters non-existent, invalid and incorrect email address 

![fail scenario](https://gyazo.com/5871a2d35f3371d4bcd7df6b65431658.png)

*** 

### Reset Password

* If there are no validation errors, render **`reset_password_success`** View 
* If Corporate ID and Corporate email is empty, render **`expire_password_reset`** View

**Controller Name:** `CorporationController/reset_password` &nbsp; **Routes:** `/corporation/reset-password/:code`

![reset password](https://gyazo.com/71a1bc1b82917b132e190842d77e273c.png)

</a>

*** 

<a name="logout">

## 4. Logout

Logging out of the page redirects the representative to the login page. Sessions and cookies will be deleted. 

Controller Name: `CorporationController/logout` 

[![corporation logout](https://i.gyazo.com/252a94a61eaf56a9bec3abccb9225a61.gif)](https://gyazo.com/252a94a61eaf56a9bec3abccb9225a61)


</a>

<br />

[Back to TOP](#top)