***

<a name="top">

## LINKS 

1. [Payment Statements](#payment)
1. [Penalties](#penalties)
1. [Incentives](#incentives)

</a>

***

<a name="payment">

## 1. Payment Statements 

_Reminder:_ For Homebased teachers, the booking fee is not equal to the salary amount. Currency can be changed into NCC, USD or Php.

***

**NCC to Currency Conversion**

![payment](https://gyazo.com/9835a48f5fd901441f3fbab870bb9f22.png) 

***

### Homebase Teachers 

**1. Overview** 

For homebased teachers, their payment summary can be found in Admin Homebased Payslip where a much detailed calculation of the payment is displayed. 

 
![overview1](https://gyazo.com/b7fe4eb79febdb8c14c9429fe29e9c7e.png)
![overview2](https://gyazo.com/d31a776593210492277db7f669e2faaa.png)
![overview3](https://gyazo.com/d401a31b033f4f4898815f74907e9ea9.png)
   
*** 

**2. Payment History**

Shows the payment history of the previous pay period. 

![payment history](https://gyazo.com/0ddf5f4c89050bfa88f12d18a621b53e.png)

*** 

### Office Base Teachers 

Salary Computation of office based teachers is different from the homebased teachers 

1. Overview
2. Payment History 

</a>

*** 
<a name="payslip">

## 2. Payslip (for Office Based Teachers)

* For homebased teachers, their payment statement is similar to admin payslip //check admin homebased payslip
* For office based teachers, their payslip is like this https://gyazo.com/d0b49635999965980b4386ccdac977fc.png 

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
 