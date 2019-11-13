## LINKS 

1. [Main Login Page](#login)
1. [Forgot Password](#pass)
1. [Inquiry](#inquiry)
1. [Logout](#logout)

*** 

<a name="login">

## 1. Main Login Page 

This is the main login page for NC Android users. Registered email address and password are required, else show validation error messages. There are conditions set for different membership types: 

|||
|||
|||
||| 



<img src="https://gyazo.com/2fe30010ea245ee61884d0e7b54b2423.png" alt="mobapplogin" width=450 height=700 />


```

//conditions for different membership types 
1. Premium Plan (Paid, free, complimentary) 
2. Family Plan (paid and free)
3. Paid (Failed Settlement)
4. Free & Free (Trial Again)
5. Temporary
6. Withdrawn 
7. Corporate


//special case scenarios 
restriction of login for users that have different currencies and language while the page language is set to another value. Example: app language is in JPY and the user currency is in USD. 


```
</a>

***

<a name="pass"> 

## 2. Forgot Password 

Users can reset their account by entering a valid and registered email address. Send email to users if the address exist and does not contain errors, else returns this message: **"Your account was not found with the information you entered. Please check again."**

**Routes:**  `/mobapp/forgot` 

<img src="https://gyazo.com/e6c6038d0e2bb61a8459b7deec5cb8e0.png" alt="mobappforgot" width=450 height=700 />

*** 

**[STEP 1]: FORGOT SENT**

An email is sent to the registered email address which contains activation code. Clicking the link redirects the user to the activate page to re-enroll a new password.  

**Controller Name:** `MobappController/forgotsent` &nbsp; **Routes:** `/mobapp/forgot/sent` 

<img src="https://gyazo.com/7f437d06b5c45961d1571c4287a5d2fc.png" alt="forgotsent" width=450 height=700 />


*** 

**[STEP 2]: FORGOT ACTIVATE** 

Opening the link redirects the user in this page. Redirect to complete page if there are no errors, else show validation error messages 

**Controller Name:** `MobappController/forgotactivate` &nbsp; **Routes:** `/mobapp/forgot/activate/:code` 

![forgot activate]()

*** 

**[STEP 3]: FORGOT COMPLETE**

The process is completed and the user can login on their accounts using the newly registered password. 

**Controller Name:** `MobappController/forgotacomplete` &nbsp; **Routes:** `/mobapp/forgot/complete`  

![forgot complete]()

</a>

*** 

<a name="inquiry">

## 3. Inquiry

For inquiries and other related concerns, user can access this page by clicking the Inquiry link. 

<img src="https://gyazo.com/4c652ea4e775b8e0f7621cdfe371578b.png" alt="inquiry" width=450 height=700 />

</a>

***  

<a name="logout">

## 4. Logout 

User logouts of the application. Redirect to login page and reset the language setting. 

//screenshot or gif here

</a>