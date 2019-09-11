```
AGENDA: 

1. arrange the documentation and make a good format out of it 
2. add anchor tags 
3. return to failed examination after completing the test to have a screenshot of the error msg ('You’ve failed the examination during the recruitment process.<br>You are not able to continue the application.<br>Thank you for your interest in applying for NativeCamp.)
4. will user redirect to last access page after logging in?  

```

***

<a name="login">

## LINKS 

1. [Recruit Login](#login)
1. [Forgot Password](#forgot)
1. [Recruit Logout](#logout)

</a>

***

## I. Recruit Login 

Both the email address and password requires valid entry otherwise user won't be able to access the page. Once login is successful, user is redirected to the _last access page_. 

* For incorrect email address or password, the display message would be **`"Invalid email address and password combination"`**

**Controller Name:** `RecruitLoginController` &nbsp; **Routes:** `/recruit/login`

![recruit login](https://gyazo.com/e988ae01e57def993426624cf8b8ab6f.png)

<br />

```
#need screenshot

failed applicant - 'You’ve failed the examination during the recruitment process.
 You are not able to continue the application. 
 Thank you for your interest in applying for NativeCamp.

```
*** 

## II. Forgot Password 

For those who forgot their password, they have to enter a valid and registered email address in order to receive a confirmation link on their email. 

**Controller Name:** `RecruitRegistrationController/forgot` &nbsp; **Routes:** `/recruit/forgot`

<img src="https://gyazo.com/a211b1065604aa047a1663ce9d6deefd.png" alt="forgotpass" width=1000 />

*** 

### Confirmation Link is Sent 

Confirmation link can be found in user's email address which will redirect to the reset password page. 

**Controller Name:** `RecruitRegistrationController/forgot_sent` &nbsp; **Routes:** `/recruit/forgot_sent`

<img src="https://gyazo.com/7bfd180083bec17160946e465d3b318b.png" alt="linksent" width=1000 />

*** 

### Reset Password 

Users will be redirected on this page once they click the confirmation email. Any problems render certain outputs cited below: 

|Possible Scenarios|Expected Output|
|:---:|:---:|
|_1. no hash is found_ <br /> _2. invalid hash_|redirect user to the /recruit/login page|
|_unmatched password and confirm password fields_|password and confirm password fields must match|

<br />

**Controller Name:** `RecruitRegistrationController/reset` &nbsp; **Routes:** `/recruit/reset`

<img src="https://gyazo.com/b8f6306495bb83f6bf180ce9c4e177da.png" alt="reset" width=1000 />

*** 

### Reset Complete 

Password change is completed. User can sign in on their account using the new password. 
 
**Controller Name:** `RecruitRegistrationController/reset_complete` &nbsp; **Routes:** `/recruit/reset_complete`

<img src="https://gyazo.com/7a9958d1e9bdb1feefddd5387ff8cda4.png" alt="resetcomplete" width=1000 />

*** 

### III. Recruit Logout

User decides to logout of the system. Logged out users will redirect on the /recruit/login page. 

Controller Name: `RecruitLogin/logout` &nbsp; Routes: `/recruit/logout`

[![Recruit Logout](https://i.gyazo.com/1bc12a276753cf2faddf2ecfef8906a2.gif)](https://gyazo.com/1bc12a276753cf2faddf2ecfef8906a2)

<br />

[Back to TOP](#top)