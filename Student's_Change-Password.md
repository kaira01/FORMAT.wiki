***

## LINKS

1. [Change Password](#change-pass)

   - [Form Validation](#form)

   - [Error Messages](#error)


***

<a name="change-pass">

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

</a>

*** 

<a name="form">

**Form Validation**

1. **`password textboxes`** 

    1.1 Required: `YES`

    1.2 State: `Editable`

    1.3 Case-sensitive: `YES` (for password textbox ONLY)

    1.4 password_confirm and password_confirm_new textbox must match

    1.5 Allow copy-paste of data: `YES`

    1.6 input mask: •

    1.7 should display error messages for invalid, empty and incorrect input 

1. **`buttons`** 

     2.1 Default State: `Enable`
     
     2.2 Shortcut Key: `None`

     2.3 should redirect to the next page if all fields are correct
   
1. **`link`** 

     3.1 Allow opening to new tab: `YES`

     3.2 should follow consistency on mouseover

     3.3 should redirect to the right URL/ screen

***

<a name="error">

**Error Messages**

|Conditions| Error Messages |
|:---:|--- |
|_empty fields_| "Please fill out this field"|
|_different current password_|"The current password is different." ("現在のパスワードがちがいます。")|
|_mismatch fields_| "Passwords do not match."|
|_invalid inputs_| "A new password is required with 8-16 characters. A new password (confirmation) is required with 8-16 characters."|


</a>
