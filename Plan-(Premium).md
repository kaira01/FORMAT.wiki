```
//follow up on failed settlement 
//bug on order 

```

***
<a name="top">

## LINKS 

1. [Premium Plan](#premium)  
1. [Successful Registration](#success) 
1. [Fail Registration](#fail)

</a>

*** 

<a name="premium">

## 1. Premium Plan

**Controller Name:** `PlanController/premium`

![plan premium](https://gyazo.com/ef0b5f0919c434398ff275d08959bfff.png)

**Possible Scenarios:**

|Conditions|Expected Results|
|:---:|:---:|
|_unsupported premium payment plan_|redirect to top page if premium payment plan not supported|
|_users who are already subscribed with the plan_|returns flash message: **`"You have already subscribed to the premium plan"`**|
|_app plan user_|return this message: **"Premium plan has already been subscribed. When transferring from app payment (Apple ID payment, Google Play payment) to credit payment, application payment cancellation procedure and credit payment plan"**|
|_corporate users_|[Error Message](https://gyazo.com/5df285f31b8b389eb126526ebb173605.png)|
|_family members_|[Error Message](https://gyazo.com/a3d8c227445748081afab8f2f3259b36.png)|

</a>

*** 

<a name="success">

## 2. Successful Registration 

**2.1 Payment Credit Charge**

**Controller Name:** `PaymentController/payment_credit_charge`

![payment credit charge](https://gyazo.com/1c238e33ecc7dc24e0c708a8511ae5ae.png) 

*** 

**2.2 Payment Credit Charge Confirm** 

**Controller Name:** `PaymentController/payment_credit_charge_confirm`

![payment credit charge confirm](https://gyazo.com/578256de52261b7ae2847dec1df4a55f.png)


*** 

**2.3 Payment Credit Charge Complete**

Controller Name: `PaymentController/credit_charge_complete`

![payment credit charge complete](https://gyazo.com/4297d249aa8bb9185d616a8532236696.png)

</a>

*** 

<a name="fail">

```
//possible scenarios for the fail
//bug on failure settlement is found 


## 3. Fail Registration 

**3.1 Payment Credit Charge**

User inputs a fail settlement card.  

https://gyazo.com/11f718a53e15d11ce00cb5a4e376f2ba.png 

***

**3.2 Payment Credit Charge Confirm** 

User proceeds to the next stage. 

https://gyazo.com/76c77a1927cbe1568e05a0ab34080e9e.png 

***

**3.3 Payment Credit Retry** 

user won't be able to proceed since the system returns an error message.  

credit card error message > Credit card registration failed. Please check your card information and try again. (>クレジットカード登録に失敗しました。カード情報をお確かめの上、再度登録をお試しください。)


** 
error: payment failure >  https://gyazo.com/62c8ea1705c2434f3ac6da2d83ddbfa7.png

*** 

**3.2 Payment Credit Retry Confirm** 


***


**3.3 Payment Credit Retry Complete**

** 
//credit response error 

failure order > Error: payment failure (Error : 決済失敗)
under maintenance > Error: under maintenance (Error : メンテナンス中)
connection error > Error : Connect Error
cardnumber error >  Error: The card number is incorrect. Please enter a single-byte number. The hyphen (-) is not required (Error : カード番号が正しくありません　半角数字で入力してください。ハイフン(-)は必要ありません。)
telno error > Error: The phone number is invalid. Please enter a single-byte number. The hyphen (-) is not required. (Error : 電話番号が正しくありません　半角数字で入力してください。ハイフン(-)は必要ありません。)
username error > Error: Please enter the name on your credit card in single-byte alphabet. ( : クレジットカードに記載されている名前を半角英字で入力してください。)
invalid client IP > Error: payment failure (Error : 決済失敗")

```

</a>

<br />

[Back to TOP](#top)