<a name="top">

## Confirmation of Billing Details 

1. [Overview](#overview)
1. [Guideline for Billing Computation](#guideline)
1. [Print Billing Details](#print)
1. [Print Invoice](#invoice)

</a>

***

Displays the billing detail of the representative, including the corporate member usage fees, textbook purchase price and  coin purchase price. (_Note: Since Corporate Premium Plan is currently under a promotion, the price is the same with Corporate Standard Plan (5950 Yen)_)

<a name="overview">

### 1. Overview

* Corporate plans are **POSTPAID**. This means that the billing date for the current month will be charge on the first day of the next month. 
* Currently (September 2019), the tax value is 8% which sums to **`6426 YEN`** (monthly usage fee + tax). With the new tax increase (10%) on October 1, 2019 the total expected amount is raised to **`6450 YEN`** on the next charge date.  

```
8% for corporate representatives whose next charge date is BEFORE November 
10& for corporate representatives whose next charge date is ON OR AFTER November
```
<br />

**Controller Name:** `CorporationController/balance_inquiry` &nbsp; **Routes:** `/corporation/balance-inquiry`

![confirmation of billing details](https://gyazo.com/45034a44bb8d6832581738f2d90db690.png)

</a>

***
<a name="guideline"> 

### 2. Guideline for Billing Computation 

**Controller Name:** `CorporateController/price` &nbsp; **Routes:** `/corporate/price`

<img src="https://gyazo.com/11773b747cf638cb772849c652de41b7.png" alt="guideline" width=1000 />

</a>

*** 

<a name="prnit">

### 3. Print Billing Details 

Representatives can print their billing details and a new tab will open. This displays the monthly usage detail, textbook purchase detail and coin purchase detail. 

**Controller Name:** `CorporateLessonHistoryController/print_payment_receivable_detail` &nbsp; **Routes:** `/corporation/print-payment-receivable-detail`

![print billing detail](https://gyazo.com/e8f21c5a772ab14914e82a9797dbc6f2.png)

</a>

*** 

<a name="invoice">

### 4. Print Invoice 

Representatives can print a copy of their invoice. A new tab opens and display the monthly usage, coin and textbook purchases. 

**Controller Name:** `CorporateLessonHistory/` &nbsp; **Routes:** `/corporation/print-payment-receivable`

![print invoice](https://gyazo.com/41b5dd97dbcb3226c1ae150853796c72.png)

</a>

<br />

[Back to TOP](#top)


