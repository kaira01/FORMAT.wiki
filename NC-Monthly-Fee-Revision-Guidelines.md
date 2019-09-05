## NC MONTHLY FEE REVISION (NC-6401)

**Description:** On October 1, 2019 00:00:00, the monthly settlement fee for Premium Plan users will change from ¥5950 to ¥6480. 

***

## I. Old/ Existing Users  

|Payment Plan | Payment Type | Next Charge Date is Before October 1| Next Charge Date is On or After October 1|
|:---:|:---:| :---: | :---:| 
|Premium Plan (Paid)|Force Update | ¥5950 | ¥6480 | 

***

### 1. Re-enroll from Unsubscribed to Premium Plan (Paid)

User unsubscribes or the Admin changes membership type to Unsubscribed. There will be NO Next Charge Date but Force Settlement is ON. Once user re-enrolls to Premium Plan (Paid), the next charge date would be **`one (1) month`** after re-enrollment date. Force Settlement will be OFF. 

*** 

### 2. Re-enroll from Free/ Failed Settlement to Premium Plan (Paid)

_Failed Settlement Checklist:_ 
*  Retry cron runs and users who place failed cards become failed settlement users. Re-enrollment is required. 
*  Admin changes membership status to failed settlement
*  User has 0 money 

***

* **SUCCESS CARD** 

For free/ failed settlement users who re-enroll to premium plan (paid) using success card, their next charge date would be **`one (1) month`** after they re-enroll.  

_Sample Scenario:_ 

|Re-enrollment Date|Next Charge Date | Monthly Settlement Fee |
|:---:| :---: | :---: | 
|September 5, 2019|October 5, 2019|¥6480|
|August 5, 2019|September 5, 2019|¥5950|

***

* **FAIL CARD** 

For free/ failed settlement users who re-enroll to premium plan (paid) using fail card, the credit card registration will fail and there will be **NO Next Charge Date** until the user inputs a success card. 

*** 

### 3. Re-enroll from Trial Again to Premium Plan (Free) 

_Description:_ can be manually adjust in Admin 

*** 

* **SUCCESS CARD** 

For trial again users who re-enroll to premium plan (free) using success card, their next charge date would be **`7 days`** after they re-enroll.  

_Sample Scenario:_ 

|Re-enrollment Date|Next Charge Date | Monthly Settlement Fee |
|:---:| :---: | :---: | 
|September 5, 2019|September 12, 2019|¥5950 |
|September 24, 2019|October 1, 2019|¥6480|

***

* **FAIL CARD**

For failed card, the process will still proceed and the next charge date will be 7 days after the re-enrollment date. After 7 days, the user becomes **FREE/ FAILED SETTLEMENT** ONLY until the card is changed to a success card. 

***

## II. New Users 

### 1. Registration 

If user is newly registered after Tuesday, September 24, 2019, the revised premium plan monthly fee of ¥ 6,480 will be applied after the 7-day free trial ends. 

*** 
 
### 2. Re-enroll from Free/ Failed Settlement to Premium Plan (Paid)

_Description:_ Within 7-day free trial period, user becomes free/ failed settlement. Can be manually adjust in Admin. 

* **SUCCESS CARD** 

User inputs success card. The next charge date would be **`one (1) month`** after re-enrollment date. (_For example:_ user re-enrolls on September 5, the next charge date would be on October 5. )

***

* **FAIL CARD** 

For fail card, the credit card registration will fail and there will be **NO Next Charge Date** until the user inputs a success card.

*** 

### 3. Re-enroll from Trial Again to Premium Plan (Free)

_Description:_ Within 7 days, user unsubscribes and re-enroll. User becomes a trial again user and would redirect to the premium plan (free). 

***  

* **SUCCESS CARD** 

User who inputs success card will redirect to 7-day free trial. Next charge date will be 7 days after the re-enrollment date. After the trial ends, user automatically becomes a premium plan (paid). 

*** 

* **FAIL CARD**

User re-enrolls and uses a failed card. User proceeds to 7-day free trial and the next charge will be 7 days after the re-enrollment date. After the trial ends, user becomes free/ failed settlement. 

