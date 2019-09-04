## NC MONTHLY FEE REVISION (NC-6401)

**Description:** On October 1, 2019 00:00:00, the monthly settlement fee for Premium Plan users will change from 5950 to 6480 yen

***

## 1. Old/ Existing Users  

|Payment Plan|Plan Type| Currency |Next Settlement Date is Before October 1| Next Settlement Date is On or After October 1|
|:---:|:---:|:---:| :---:| :---:|
|Premium Plan (Paid)|Force Update| JPY | ¥ 5950 | ¥ 6480 | 

***

### Free/ Failed Settlement to Premium Plan 

**Failed Settlement** 

_Description:_  users whose membership type is failed settlement won't have a next charge date. 

_Checklist:_ 

* no amount left on credit card
* error in credit card 
* failed by ADMIN 



```
//failed settlement == free trial 

- happens when the card has no amount left 
- during credit card change 

//trial again 

- manually set in admin 
- there will be no next settlement date 

```


After 7-day trial period, free trial users will automatically change to premium plan users unless member has a FAILED card. 

***

**1. Success Card** 

_Checklist:_ 

* no error in credit card info 
* has enough amount
* not failed by ADMIN 

_Expected Result:_ Free trial users will automatically change to Premium Plan users and the new monthly settlement fee will be applied if the next charge date is ON or AFTER October 1, 2019. 

***  

**2. Fail Card**  

_Checklist:_ 

* failed by ADMIN 
* error in credit card info 
* lack amount 

_Expected Result:_ User will become a free user. There will be no settlement fee. 

*** 

### Credit Card Change 

_Description:_ Premium Plan or Free Trial users changed credit card information. 




***

```

## 2. Newly Registered Users  

Newly registered users 
 

### Registration 

1. IF the next settlement date is before October 1, monthly payment fee is ¥ 5950 
2. IF the next settlement date is ON or AFTER October 1, monthly payment fee is ¥ 6480

*** 



1.1 before OCTOBER 1 
   - settlement fee would be 5950 
 
1.2 OCTOBER 1 and ABOVE 
    - settlement fee would be 6480    

*** 

2. FROM FREE TO PREMIUM (after 7 day trial, the next charge date would be next month)  ID = 14; payment plan = premium plan ; currency_code = JPY ; plan type = force update 

2.1 Success (card is ok)
* if the next charge date is before oct 1, amount is 5950 
* if the next charge date above oct 1, amount is 6480 

2.2 Fail (card is not ok) 
* retry; re-enroll and loop until success. 



***

1. CREDIT CARD CHANGE (before OCTOBER 1)

Success - charged user with 5950 fee  

Fail - make user a free user; re-enroll (ID = 1)

*** 

2. CREDIT CARD CHANGE (on or after OCTOBER 1)

Success - charged user with 6480 ID = 14 

Fail - make user a free user; re-enroll ID = 1 


```
