***
<a name="top">

## LINKS 

1. [Coin](#coin)
1. [Coin History](#coinhistory)
1. [Coin Purchase](#coinpurchase)
1. [Coin Receiving Box](#coinbox) > this is still in progress 

</a>

*** 

```
//member tries to add more coins 

this will return this error message > https://gyazo.com/9ab20dc45fc3c19e9cc9c42e893b8817 

```

<a name="coin">

## 1. Coin 

Coins are used to book a lesson. For unsupported currency code, the user will be redirected here **`(/)`**.  

**Controller Name:** `PointsController` &nbsp; **Routes:** `/coin`

![coin](https://gyazo.com/c0a0e79af7a2ce99db5e6bf50c40acde.png)

</a>

***

<a name="coinhistory">

## 2. Coin History 

This allow users to check their previous transactions. Display limit is **`10`** per page and the contents are arranged in **`DESCENDING ORDER based on DATE AND TIME`**. 

![coin history](https://gyazo.com/6a7147db91f774e7fa30dcb956f620ae.png)

***

<a name="coinpurchase">

## 3. Coin Purchase 

Users can purchase additional coins which have an equivalent amount of money.

**Controller Name:** `PointsController/confirm` &nbsp; **Routes:** `/coin/confirm`

![coin purchase](https://gyazo.com/34f458baca4b2055bf632bf6fd12a353.png) 

***

**3.1 Success**

<img src="https://gyazo.com/e8c969dde98779eed3ddf44577f32c80.png" alt="success" width=500 height=250 />

***

**3.2 Fail** 

<img src="https://gyazo.com/cd7002641c47f0af67561361549067bc.png" alt="fail" width=500 height=250 /> 

***

**Membership Conditions:** 

|Membership Type |Possible Outputs|
|:---:|:---:|
|_Family members with 'Allow Purchase' permission_|can buy coins|
|_Family members with 'Do not Allow Purchases' permission_|cannot buy coins [(flash message)](https://gyazo.com/74e5c289630888919e23bc3badd69bff.png)|
|_Free members_|redirect to plan/trial [(flash message)z](https://gyazo.com/ef908023a311bb6468b294fd93611d2c.png)|
|_Corporate members_|[error message](https://gyazo.com/0c530de7d17ff93c1994b868bcb7c604.png)|

***

**Other Conditions:**

|Conditions|Possible Outputs|
|:---:|:---:|
|_money is 0_|"invalid money"|
|_user has no relations to any credit card companies and failed to pay_|redirect to /user/payment/payment_credit_charge|
|_user is affiliated with telecomcredit_|redirect to /user/payment/payment_credit_change |
|_invalid company_|return "invalid card company" |
|_check if telecom_|redirect to /payment/payment_credit_change |
|_check if double check flg_|redirect to /campaign/regist_information|

</a>

*** 

<a name="coinbox">

```
//this one needs further clarification and will need a completed reserved lesson 

 
4. Coin Receiving Box 

Used as a basis for all future grants and bonuses 

no coins > 

with coins > 

```

</a>


<br />

[Back to TOP](#top)

