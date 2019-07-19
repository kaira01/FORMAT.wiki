## 1. Change Password

This page allows the user to change old passwords into a new one. 

![change password](https://gyazo.com/08bbfbe7b87aa4edcabb08db3c871a1c.png)

> **Controller Name:** `AccountController/changePass ` &nbsp; **Routes:** `/account/change-pass`

**Page Link**

- [here](http://faq.nativecamp.net/print/faq/3791)

***

**Completed the Process**

If successful, the new password is save and can be use when the user login again to **NativeCamp**. 

![change password complete](https://gyazo.com/73bf083e2ad34c83f403c128bb33976e.png)

> **Controller Name:** `AccountController/changePassComplete `&nbsp; **Routes:** `/account/change-pass/complete`


*** 

**Error Messages**

|Conditions| Error Messages |
|:---:|--- |
|_empty fields_| "Please fill out this field"|
|_different current password_|"The current password is different." ("現在のパスワードがちがいます。")|
|_mismatch fields_| "Passwords do not match."|
|_invalid inputs_| "A new password is required with 8-16 characters. A new password (confirmation) is required with 8-16 characters."|
