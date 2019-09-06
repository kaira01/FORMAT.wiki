```
1. lack office based payslip 
2. service charge is deducted from the payment refer to teacher guidelines/ payment (works for home base teachers)

```

***

<a name="top">

## LINKS 

1. [Payment Statements](#payment)
2. [Payslip(Office Based Teachers)](#payslip)
1. [Penalties](#penalties)
1. [Incentives](#incentives)

</a>

***

<a name="payment">

## 1. Payment Statements 

_Note:_ For Homebased teachers, the booking fee is not equal to the salary amount. (Example: Booking fee is around 100 NCC, teacher will get 60-70 NCC). NativeCamp coins will be converted to currency. 

***

**NCC to Currency Conversion**

![payment](https://gyazo.com/9835a48f5fd901441f3fbab870bb9f22.png) 

***

### 1.1 Overview 

Shows the computation based on the current cut-off period. 
 
![overview1](https://gyazo.com/b7fe4eb79febdb8c14c9429fe29e9c7e.png)
![overview2](https://gyazo.com/d31a776593210492277db7f669e2faaa.png)
![overview3](https://gyazo.com/d401a31b033f4f4898815f74907e9ea9.png)
   
*** 

### 1.2 Payment History

Shows the payment history of the previous pay periods. 

![payment history](https://gyazo.com/18b729e8c8b4d8ac7447f45657c5030c.png)

</a>

*** 
<a name="payslip">

## 2. Payslip (for Office Based Teachers)

Displays the summary of computation within a pay period of a month. 

**Controller Name:** `PayslipController`

![office based](https://gyazo.com/d0b49635999965980b4386ccdac977fc.png) 

</a>

***
<a name="penalties">

## 3. Penalties

Penalties are applied to teachers who cancel a lesson and the amount varies on the rank coin ID and numbers set by Admin. _Note:_ **`Teacher Auto Cancellation`** is the only cancellation possible for Office Based Teachers 

_Example:_ 

**Controller Name:** `HBTeacherPayrollController/basicAmount` &nbsp; **Routes:** `admin/home-based`

![home based penalty](https://gyazo.com/902f6a1d75fa214d480dde0a929d6ed5.png) <br />

_Penalty Details:_

If homebased teacher rank coin id is 13, then the amount of cancellation varies depending on the length of cancellation. Teacher Cancellation (1-12) deducts 10

<img src="https://gyazo.com/159ef7b41461dd99eab30f8fb283fff6.png" alt="penalty" width=1000 />

 
</a>

***

<a name="incentives">

## 4. Incentives  

Incentives are awarded to teachers who accomplished a certain milestone. Values of incentive vary based on rank coin ID and the amount set by ADMIN. 

_Example:_

**Controller Name:** `HBTeacherPayrollController/basicAmount` &nbsp; **Routes:** `admin/home-based`

![incentives](https://gyazo.com/a29d28750c20dba5cd49431cbe4d1fa1.png)

***

**PAY PERIOD:** 

* Pay period: 6th - 20th
* Pay period: 21st - 5th of next month

***

|Incentive |Description|
|:---:|:---:|
|_Lesson Incentive_ |When teacher successfully completed 100 slots (Sudden and Booked) during pay period.|
|_New Registration Incentive_|When teacher successfully completed 100 slots (Sudden and Booked) in two weeks after his/her account was activated. |
|_No Cancellation Incentive_|When teacher successfully completed 20 Booked Slots without cancellation during a pay period.|
|_Introducing Tutors Incentive_|To a tutor who introduced another tutor. When an introduced tutor successfully completed the first lesson in two weeks after his/her account was activated.|
|_Ranking Incentive_|Teachers who belonged to top 20 ranking based on categories (highest rating of the month and highest number of lessons conducted for a month)|

***

**Ranking Incentive**

**Controller Name:** `GuideController/page` &nbsp; **Routes:** `/teacher/guide/payment/fee`

![ranking incentive](https://gyazo.com/0cc6bdbe92d7c0123817d62b4e9bc2b4.png)

</a>

[Back to TOP](#top)
 