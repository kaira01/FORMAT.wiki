## LINKS 

1. [Administrator Registration](#register)
1. [Login](#login)
1. [Logout](#logout)

***
<a name="register">

## 1. Administrator Registration 

Adding a partner administrator follows the same process in adding other admin types. Admin type should be **"Partner Page"** to access the partner pages: Admin partner can expect for limited accessibility. 

**Controller Name:** `AdminManageController/register` &nbsp; **Routes:** `/admin/admin_manage/register` 

![registration](https://gyazo.com/27b40a95c683beeea7ba9d24b4367a65.png)


</a>

***

<a name="login">

### 2. Login 

Only registered admin with access right of partner page can view the contents of this page. 

* If the partner admin account is not activated, return error message: **"Your account is not yet activated"**
* If there is no info on fields or there are errors, return message: **"Login ID or password is incorrect"**

*** 

**Controller Name:** `PartnerController/login` &nbsp; **Routes:** `/partner/login` 

![partner login page](https://gyazo.com/a0f216403ed9e97856973e7cafd07c4d.png)

</a>

***

<a name="logout"> 

### 3. Logout 

Logging out of the partner page redirects the partner admin to the login page `/partner/login`

**Controller Name:** `PartnerController/logout` &nbsp; **Routes:** `/partner/logout` 

[![partner logout](https://i.gyazo.com/073d495482cde1ac451fbab898a14d4f.gif)](https://gyazo.com/073d495482cde1ac451fbab898a14d4f)

</a>
