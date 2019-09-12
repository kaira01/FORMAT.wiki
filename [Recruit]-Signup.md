
***
<a name="top">

## LINKS 

1. [Recruit Signup](#signup)
1. [Contact Us / Recruit Inquiry Form](#contact)

</a>

***

<a name="signup">

## 1. Recruit Signup

For individuals invited to become a teacher, they can log in on recruit page and follow the signup process to complete the registration. 

**Possible Scenarios**

|Possible Scenarios|Expected Outputs|
|:---:|:---:|
|_errors in email address_|invalid email address|
|_existing email address_|email is already taken|
|_errors in password_|Password field must contain 7-16 alphanumeric characters|

<br />

**Controller Name:** `RecruitRegistrationController` &nbsp; **Routes:** `/recruit/signup`

![recruit signup](https://gyazo.com/827c75111b20c8ba676e619de45d549b.png) 


***  

### [STEP 1]: Signup Email

User applies and completes the step. A verification email is then submitted on the inputted email and once the URL is clicked, user proceeds to the next step. 

**Controller Name:** `RecruitRegistration/signup_cert_mail` &nbsp; **Routes:** `/recruit/signup_cert_mail`

![signup cert mail](https://gyazo.com/8b5cec3d4d334b3001a4b609ed4698cb.png)

<br />

**Recruitment Time**

Displays all the available time period within a week for demo and system check: 

![recruitment time](https://gyazo.com/05b2463b1164a24156a46995d06b210f.png)

*** 

### [STEP 2]: Signup Complete 

If the email is verified, the screenshot below is the expected message. For expired verification links, the expected display message would be **`"Your verification email link has expired. Please signup again."`** 

**Controller Name:** `RecruitRegistration/signup_cert_complete` &nbsp; **Route:** `/recruit/signup_cert_complete`

![signup cert complete](https://gyazo.com/84389c7fadd6c708e1c3bd59f0d8e5c2.png)

*** 

### [STEP 3]: Signup User Information 

To complete the signup process, user is requested to add information on the fields mark with asterisk (*). 

|Possible Scenarios|Expected Output|
|:---:|:---:|
|_empty timezone field_|Please select timezone|
|_non-existing referrer email_|Referrer not found|
|_date of birth is below 18 years old_|Applicants must be 18 years old |

<br />

**Controller Name:** `RecruitRegistration/signup_userinfo` &nbsp; **Routes:** `/recruit/signup_userinfo`

<img src="https://gyazo.com/e76ef25a7801af7d36df19fd317b26a3.png" alt="userinfo" width=1000 />

*** 

### [STEP 4]: Signup User Info Confirm 

If there is an error with the confirmation procedure, the display message would be, **`"Something went wrong with your registration Please try again"`**

**Controller Name:** `RecruitRegistration/signup_userinfo_confirm` &nbsp; **Routes:** `/recruit/signup_userinfo_confirm`

<img src="https://gyazo.com/d42e8a5f4ddcb65f18d88823f95329b4.png" alt="userconfirm" width=1000 />


</a>

*** 

<a name="contact">

## 2. Contact Us/ Recruit Inquiry Form 

For inquiries and concerns related to the page, users can access this link. But they have to fill up the fields mark with asterisk (*) before submitting the form. 

**Controller Name:** `RecruitContactController` &nbsp; **Routes:** `/recruit/contact`

![contact us](https://gyazo.com/0ded9650ea7cb1360317709afcc0a713.png)

*** 

### Recruit Contact Confirm 

User is prompted to confirm the provided details and once the submit button is chosen, the inquiry proceeds to complete stage. 

**Controller Name:** `RecruitContact/contact_confirm` &nbsp; Routes: `/recruit/contact/confirm`

![recruit contact confirm](https://gyazo.com/6feb537f5b47738f2ecaae40f0dd7ecb.png)

***

### Recruit Contact Complete 

Inquiry is completed and can be viewed on Admin's Teacher Inquiry.  

**Controller Name:** `RecruitContact/contact_complete` &nbsp; **Routes:** `/recruit/contact/complete`

![recruit contact complete](https://gyazo.com/3f6c961ecf803c4b7f76cc9177133ae0.png)

<br />

_Admin Teacher Inquiry (Example):_

**Controller Name:** `HomeBaseInquiryController` &nbsp; **Routes:** `admin/teacherinquiry`

![admin teacher inquiry](https://gyazo.com/0dd8c0f8e13d0978fa0a1ab92efffbac.png)

</a>

<br />

[Back to TOP](#top)
