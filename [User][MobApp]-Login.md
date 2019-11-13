<a name="top">

## LINKS 

1. [Main Login Page](#login)
1. [Forgot Password](#pass)
1. [Inquiry](#inquiry)

</a>

*** 

<a name="login">

## 1. Main Login Page 

This is the main login page for NC Android users. Registered email address and password are required, else show validation error messages. 

* Redirect user to Register page if the registration process is incomplete. 

<img src="https://gyazo.com/2fe30010ea245ee61884d0e7b54b2423.png" alt="mobapplogin" width=450 height=700 />

</a>

***

<a name="pass"> 

## 2. Forgot Password 

Users can reset their account by entering a valid and registered email address. Send email to users if the address exist and does not contain errors, else returns this message: **"Your account was not found with the information you entered. Please check again."**

**Routes:**  `/mobapp/forgot` 

![forgot password](https://gyazo.com/f1c43e7b7a784e6ff354e03cd6e9694c.png)

*** 

**[STEP 1]: FORGOT SENT**

An email is sent to the registered email address which contains activation code. Clicking the link redirects the user to the activate page to re-enroll a new password.  

**Controller Name:** `MobappController/forgotsent` &nbsp; **Routes:** `/mobapp/forgot/sent` 

![forgot sent](https://gyazo.com/ea4fe504bf2e3d633fabc84ba812d732.png)

*** 

**[STEP 2]: FORGOT ACTIVATE** 

Opening the link redirects the user in this page. Redirect to complete page if there are no errors, else show validation error messages 

**Controller Name:** `MobappController/forgotactivate` &nbsp; **Routes:** `/mobapp/forgot/activate/:code` 

![forgot activate](https://gyazo.com/089fe06939571c99eac053cfa910056c.png)


*** 

**[STEP 3]: FORGOT COMPLETE**

The process is completed and the user can login on their accounts using the newly registered password. 

**Controller Name:** `MobappController/forgotacomplete` &nbsp; **Routes:** `/mobapp/forgot/complete`  

![forgot complete](https://gyazo.com/c329044e4c4868840c5a985a9377b1ce.png)

</a>

*** 

<a name="inquiry">

## 3. Inquiry

For inquiries and other related concerns, user can access this page by clicking the Inquiry link. 

<img src="https://gyazo.com/4c652ea4e775b8e0f7621cdfe371578b.png" alt="inquiry" width=450 height=700 />

</a>

<br />

[Back to TOP](#top)