```
store/credit
store/credit_form

```

***

<a name="top">

## LINKS 

1. [Online Store](#online)
    - [Store Delivery Details](#store)
1. [Purchase Success](#purchase-success)
1. [Purchase Fail](#purchase-fail)
1. [Store Credit](#store-credit)

</a>

***

<a name="online">

## 1. Online Store (Teaching Materials Purchase)

An online store for purchasing textbooks that suit the course and the student's level. 

**Controller Name:** `StoreController/store` &nbsp; **Routes:** `/store`

![store](https://gyazo.com/d6e0637fec13525d02886975fbb0d372.png)

</a>


***

<a name="store">

**1.1 Store delivery details** 

Delivery information can be registered/ updated here before the users take the next step. 

**Controller Name:** `StoreController/store_delivery` &nbsp; **Routes:** `/store/delivery`

![screenshot](https://gyazo.com/c6735857b720727697d16f8f79026675.png)

**Error Messages:** 

|Conditions|Error Messages|
|:---:|:---:|
|_invalid length (first name)_|"Please enter your name." ("お名前を入力してください。")|
|_invalid length (furigana)_|"Please enter a reading." ("フリガナを入力してください")|
|_invalid length (postal code)_|"Please enter a zip code." ("郵便番号を入力してください。")|
|_invalid number (postal code)_|"Please enter the zip code in half-width numbers." ("郵便番号を半角数字で入力して下さい。")|
|_invalid min max (postal code)_|"Please enter a valid string length." ("有効な文字列の長さを入力してください。")|
|_invalid length (prefecture)_|"Please select a state" ("都道府県を選択してください。")|
|_invalid length (City)_|"Please enter the city." ("市区町村を入力してください。")|
|_invalid length (address)_|"Please enter the address" ("番地を入力してください。")|
|_invalid length (phone number)_|"Please enter a phone number." ("話番号を入力してください")|
|_invalid number (phone number)_|"Please enter the phone number in single-byte numbers." ("電話番号を半角数字で入力して下さい")|
|_invalid min max (phone number)_|"Please enter a valid string length." ("有効な文字列の長さを入力してください")|

</a>

***

<a name="purchase-success">

## 2. Purchase Success 

**Confirm the Order** 

**Controller Name:** `StoreController/store_confirm` &nbsp; **Routes:** `/store/confirm`

![screenshot](https://gyazo.com/5a34aaacc15ceb4fa26a7d01b39bb254.png)

*** 

**Complete the Order** 

**Controller Name:** `StoreController/complete` &nbsp; **Routes:** `/store/complete`

![screenshot](https://gyazo.com/5b185ed8639fa328eaf32af6e4858a45.png) 

</a>

*** 

<a name="purchase-fail">

## 3. Purchase Fail 

**Settlement Failed**

If the user has a failed card, the system will render this view. This means that the settlement failed. 

**Controller Name:** `StoreController/store_failure` &nbsp; **Routes:** `/store/failure`

![screenshot](https://gyazo.com/475769411649519dd7ea07fcbf6ed9c0.png)

</a>

***

<a name="store-credit">

## 4. Store Credit 

**Store Credit** 

**Controller Name:** `StoreController/credit` &nbsp; **Routes:** `/store/credit`

* if store items and destination address don't exist, return to confirm 

> redirect to this route `/store/confirm?error=credit_form_missing_params`

* mismatch token 

> redirect to this route `/store/confirm?error=credit_form_token_mismatch`

* check if payment transaction was generated 

> redirect here `/store/confirm?error=credit_form_token_error`


***

**Store Credit Form**

**Controller Name:** `StoreController/store_credit_form` &nbsp; **Routes:** `/store/credit_form`

</a>

<br />

[Back to TOP](#top)