## LINKS

**MobApp User Registration**

1. [MobApp Student Registration](#register)
1. [MobApp Register User Info](#registerinfo)
   * [With Complimentary Code](#complimentary)
   * [Without Complimentary Code](#without)


*** 

## 1. MobApp Student Registration 

Student enrolls in NC using their devices. Should display validation error messages for incorrect, empty and invalid entries on the fields. Country code is based on IP Address. (Geo IP Location)

* If zeus is under maintenance, redirect user to `/user/error_credit_maintenance?app=on`
* If user is not created in database, redirect to `/Mobapp/Retrypage`
* By default, the the Payment Plan id = 1 (Free Trial) and Price id = 12 (Free Trial)


*** 

**Controller Name:** `MobappController` &nbsp; **Routes:** `/mobapp/index`

<img src="https://gyazo.com/5222a8d916cefd6852278ef7a99e0402.jpg" alt="mobappregister" width=450 height=700 />


</a>

***

<a name="registerinfo">

## 2. MobApp Register User Info 

User proceeds to the second step once they have enrolled a valid email address. Complimentary codes are optional. 

<a name="complimentary">

### WITH COMPLIMENTARY CODE

Complimentary codes are only available for apps only. PC Users cannot use and enter codes. Display error messages if the complimentary codes used are : 

* Expired 
* Reached the maximum number of accounts 
* Does not exist 

*** 

**Controller Name:** `MobappController/user_info` &nbsp; **Routes:** `/mobapp/register/user_info`

<img src="https://gyazo.com/d765631325c79786d5a011110e064e79.jpg" alt="secondstep" width=450 height=700 />

*** 

**Coupon Code Credit**

Complimentary code is entered right before the user inputs card number. Target platforms are only for the apps and not for PC. The created account will no longer be available if any of the following conditions are met (re-enrollment / credit card registration required)

* When the usage period has passed
* When the lesson maximum limit has been reached

<img src="https://gyazo.com/1da45b0b2eb55a9c6f9adfcaec5c9e48.jpg" alt="couponcode" width=450 height=700 />

```
if this is successful, redirect user to notice to user and then to registration questionnaire 

```
*** 

### WITHOUT COMPLIMENTARY CODE

Users who did not enter a complimentary code will redirect to 7-day free trial. Set membership type to Temporary as default and then change to Premium Plan (Free) 


<img src="https://gyazo.com/d6b8a172932d54b6b3c32b0246088586.jpg" alt="without" width=450 height=700 />

<img src="https://gyazo.com/554f829428ed04d3cd50d3b51e9e1562.jpg" alt="credit card" width=450 height=700 />


2. page that displays the credit card info details of the student 
3. 7 day free trial 
4. Questionnaire 

*** 

## Coupon Code Credit 


*** 

Controller Name: `` &nbsp; Routes: `/mobapp/register/coupon_code_credit` 

![screenshot](https://gyazo.com/1c8adfaf6982397fbfbbf4a2a5dd119c.png)
 
```

on admin side, by default, the membership type is temporary. Once user agrees to send notice to user, then change membership type to Premium Plan (Complimentary)

automatically detects device and platform 
```


***

NOTICE TO USER

With or without the complimentary codes, user will redirect to this page. 

**Controller Name:** `` &nbsp; **Routes:** `/mobapp/register/notice_to_user`

![mobapp register notice to user](https://gyazo.com/29c1d3de91c38c5315df0761bf5f0ed5.png)


*** 

REGISTRATION QUESTIONNAIRE 

/mobapp/register/register_questionnaire
![registration questionnaire](https://gyazo.com/bd8eb95219083144adc8356b66626831.png)
![registration questionnaire](https://gyazo.com/a96b274f2f4e3108d3816e9aff873504.png)
![registration questionnaire](https://gyazo.com/071f72837578e4704969e61b4b8ad3fe.png)






