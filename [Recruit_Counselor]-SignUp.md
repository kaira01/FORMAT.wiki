
***

<a name="top">

## LINKS 

1. [Recruit Counselor SignUp](#signup)
1. [Contact Us](#contact)

</a>

***

<a name="signup">

## 1. Counselor SignUp/ Register 

Recruits who apply as a Counselor will have to signup/ register first before gaining access to teacher page. By default, the language is in **`Japanese`**

|Possible Scenarios|Expected Output|
|:---:|:---:|
|_empty email add_|Invalid email address|
|_empty password_|Password field must contain 7-16 alphanumeric characters.|
|_existing mail add_|Email is already taken|

*** 

**Controller Name:** `RecruitCounselorRegistrationController` &nbsp; **Routes:** `/recruit_counselor/signup`

![counselor signup](https://gyazo.com/8a3a2e7ee924bc2c88072ebb8ab32db0.png)

*** 

### [STEP 1:] Validate Mail Confirm 

Form validation errors will be on display if there are errors on both or either the email address or password fields. 

**Controller Name:** `RecruitCounselorRegistrationController/signup_cert_mail` &nbsp; **Routes:** `/recruit_counselor/signup_cert_mail`

![counselor signup cert mail ](https://gyazo.com/63357b11265eb46650f8423e0e9a81b8.png)

*** 

### [STEP 2:] Validate Mail Complete  

By clicking the URL found on email address, recruit counselor will redirect here:

|Possible Scenarios|Expected Message|
|:---:|:---:|
|_hash is not provided_|redirect to **`/recruit_counselor/`** |
|_hash is not found or the verification link has expired_|redirect to **`/recruit_counselor/signup`**. FlashMessage: **`"Your verification email link has expired. Please signup again"`** |

***

**Controller Name:** `RecruitCounselorRegistrationController/signup_cert_complete` &nbsp; **Routes:** `/recruit_counselor/signup_cert_complete`

![cert complete](https://gyazo.com/9e8fbb7a8cfba77b05b71f30dcfcff9c.png)

*** 

### [STEP 3:] Signup User Info 

Recruit counselors are prompted to fill in the data form which will be stored ON ADMIN side. All fields marked with asterisk (*) are required and would need valid entry. 

|Possible Scenarios|Expected Message|
|:---:|:---:|
|_errors on Recruit ID_|redirect to **`/recruit_counselor/`** |
|_errors in timezone field_|ERROR MESSAGE: "Please Select Timezone"|

*** 

**Controller Name:** `RecruitCounselorRegistrationController/signup_userinfo` &nbsp; **Routes:** `/recruit_counselor/signup_userinfo`

![signup user info](https://gyazo.com/8318f8e4b10511d874d76bf2bcf6977a.png)


*** 

### [STEP 4:] Signup User Info Confirm 

IF timezone is unset, display error message; **`"Something went wrong with your registration Please try again"`**, else redirect user to the next step. 

**Controller Name:** `RecruitCounselorRegistrationController/signup_userinfo_confirm` &nbsp; **Routes:** `/recruit_counselor/signup_userinfo_confirm`

![signup user info confirm](https://gyazo.com/a77144f745e358f222f526581508a780.png)
 
*** 

### [STEP 5:] Agreement 

Here are the expected display modals for each response: 

|Agree/ Disagree|Screenshot|
|:---:|:---:|
|Recruit Counselor Disagrees|![disagree](https://gyazo.com/53c27b74f540cc5dfd1b8bdf530dd606.png)|
|Recruit Counselor Agrees|![agrees](https://gyazo.com/0f05bda6e61c4f63bda06941f4ccb1e8.png)|

*** 

**Controller Name:** `RecruitCounselorContractController` &nbsp; **Routes:** `/recruit_counselor/agreement`

![agreement phase 1](https://gyazo.com/1bec62c71ab1e0209337d97fd9b22c57.png)
![agreement phase 2](https://gyazo.com/1f41f1208148b5a6614c4e426acab66a.png)

*** 

### [STEP 6:] Registration Complete 

Once the registration is completed, registration information is stored on Admin Teacher List. Counselor can also login to the page. 

**Controller Name:** `RecruitCounselorContractController/complete` &nbsp; **Routes:** `/recruit_counselor/registration_complete`

![registration complete](https://gyazo.com/f138e50ccec734af0487d61d6bfae469.png)
 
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

If Admin replies to the inquiry, recruit counselor receives an email response. 

**Controller Name:** `HomeBaseInquiryController` &nbsp; **Routes:** `admin/teacherinquiry`

![admin teacher inquiry](https://gyazo.com/0dd8c0f8e13d0978fa0a1ab92efffbac.png)

</a>

<br />

[Back to TOP](#top)
