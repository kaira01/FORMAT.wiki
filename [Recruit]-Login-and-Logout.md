***

<a name="top">

## LINKS 

1. [Recruit Login](#login)
1. [Forgot Password](#forgot)
1. [Recruit Logout](#logout)

</a>

***

<a name="login">

## 1. Recruit Login 

If LOGIN is successful, user is redirected to the _last accessed page_. An incorrect email address or password displays this message: **```"Invalid email address and password combination" ```**

**Controller Name:** `RecruitLoginController` &nbsp; **Routes:** `/recruit/login`

![recruit login](https://gyazo.com/e988ae01e57def993426624cf8b8ab6f.png)

</a>

*** 

**Failed Applicants**

For applicants who **FAILED** the English Proficiency Test, signing in to the recruit page renders this display message:  

![failed applicant](https://gyazo.com/f505c5b068bc1723dfa4b20834a63252.png)

*** 

<a name="forgot">

## 2. Forgot Password 

A confirmation link will be sent after recruit enters valid and registered email address. 

**Controller Name:** `RecruitRegistrationController/forgot` &nbsp; **Routes:** `/recruit/forgot`

<img src="https://gyazo.com/a211b1065604aa047a1663ce9d6deefd.png" alt="forgotpass" width=1000 />

*** 

**Non-existent email accounts**

For nonexistent email accounts, the system returns this message: 
 
![nonexistent email accounts](https://gyazo.com/78575fdc0d8f96784edf43a4f71aad1e.png)

*** 

### Confirmation Link is Sent 

**Controller Name:** `RecruitRegistrationController/forgot_sent` &nbsp; **Routes:** `/recruit/forgot_sent`

<img src="https://gyazo.com/7bfd180083bec17160946e465d3b318b.png" alt="linksent" width=1000 />

*** 

### Reset Password 

Users will be redirected on this page once they click the confirmation link. For certain scenarios, these are some expected outputs: 

|Possible Scenarios|Expected Output|
|:---:|:---:|
|_1. no hash is found_ <br /> _2. invalid hash_|redirect user to the /recruit/login page|
|_unmatched password and confirm password fields_|password and confirm password fields must match|

<br />

**Controller Name:** `RecruitRegistrationController/reset` &nbsp; **Routes:** `/recruit/reset`

<img src="https://gyazo.com/b8f6306495bb83f6bf180ce9c4e177da.png" alt="reset" width=1000 />

*** 

### Reset Complete 

Password change is **COMPLETE**. User can now sign in on their account using the new password. 
 
**Controller Name:** `RecruitRegistrationController/reset_complete` &nbsp; **Routes:** `/recruit/reset_complete`

<img src="https://gyazo.com/7a9958d1e9bdb1feefddd5387ff8cda4.png" alt="resetcomplete" width=1000 />

</a>

***

<a name="logout"> 

### 3. Recruit Logout

User decides to logout of the system. Logged out users will redirect on the Recruit Login Page. 

Controller Name: `RecruitLogin/logout` &nbsp; Routes: `/recruit/logout`

[![Recruit Logout](https://i.gyazo.com/1bc12a276753cf2faddf2ecfef8906a2.gif)](https://gyazo.com/1bc12a276753cf2faddf2ecfef8906a2)

</a>

<br />

[Back to TOP](#top)