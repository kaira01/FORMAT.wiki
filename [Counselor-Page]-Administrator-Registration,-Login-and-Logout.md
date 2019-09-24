***
<a name="top">

## LINKS 

1. [Administrator Registration](#register)
1. [Login](#login)
1. [Logout](#logout)

</a>

***

**Overview:** Counselor pages consist of pages linked directly from the Admin side. However, the access level is limited only to the list of members, management and lesson history logs. 

<a name="register">

## 1. Administrator Registration 

An administrator registration is required to login to counselor pages. Admin Type should be **`"Counselor Page"`** in order to access the Counselor pages. 

**Controller Name:**`AdminManageController/register`  &nbsp; **Routes:** `/admin/admin_manage/register`

![administrator registration](https://gyazo.com/92048cec26028cb33aa480dcfe8a042c.png)

*** 

<a name="login">

## 2. Counselor Login 

* If ADMIN information is available, but status is inactive, return error message : "Your account is not yet activated"
* If there is no information available, return error message: "Login ID or password is incorrect"

**Controller Name:** `CounselorController/login` &nbsp; Routes: `/counselor/login`

![Counselor login](https://gyazo.com/8f4daa6d67b45b1eabdb3b946d1b7a97.png) 

</a>

***

<a name="logout">

## 3. Counselor Logout

Logging out of the page redirects counselor admin to the main login page **`/counselor/login`**

**Controller Name:** `CounselorController/logout` &nbsp; **Routes:** `/counselor/logout`

[![Counselor logout](https://i.gyazo.com/2b7798fb5dc10c0b07b57fada9958e86.gif)](https://gyazo.com/2b7798fb5dc10c0b07b57fada9958e86)

</a>

<br />

[Back to TOP](#top)
