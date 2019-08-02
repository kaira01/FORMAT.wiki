***

<a name="top">

## LINKS 

1. [Card Information Change](#infochange)
1. [Credit Card Information Change Complete](#infocomplete)
1. [Failure Family](#failure-family)

</a>

*** 

**Membership Conditions**

|Membership Type|Expected Result|
|:---:|:---:|
|_Corporate User_|redirect to /user/error_corporate_account |
|_Free user_|redirect to /plan/plan_list or 301 <br /> Message: `towards the free membership can not be card change`| 

*** 

## 1. Card Information Change 

Users can change/ update the information of their credit card.  

**Controller Name:** `PaymentController/payment_credit_change`    

![credit card info change](https://gyazo.com/064029ee59ec80c997286c39a6b818e7.png) 

***

**Error Messages**

|  Conditions|  Error Messages |
|:---:	|:---:  |
|_credit card error_|"Credit card registration failed. Please check your card information and try registering again."("クレジットカード登録に失敗しました。カード情報をお確かめの上、再度登録をお試しください。")|
|_empty credit card number_ | "Please enter "card number." ("「カード番号」を入力してください。") |
|_invalid credit card number_ |" Please input "Card number" correctly." ("「カード番号」を正しく入力してください。") |
|_no selected EXPIRATION date MONTH_ | "Please enter "expiration date (month)." ("「有効期限(月)」を入力してください。")|
|_no selected YEAR for expiration date_ | "Please enter "expiration date (year)." ("「有効期限(年)」を入力してください。")|
|_no selected EXPIRATION date MONTH and YEAR_ | "Please enter "expiration date (year)." ("「有効期限(年)」を入力してください。")|
|_credit card name is incorrect / empty / has special chars_ | "Card name incorrect Please enter the name written on the credit card in single-byte alphabets."("カード名義が正しくありません　クレジットカードに記載されている名前を半角英字で入力してください。") |

***

**Credit Response Error**

|Condition|Expected Result|
|:---:|:---:|
|Failure Order| "Error:Payment Failure" ("Error:決済失敗")|
|Under Maintenance|"Error:Under Maintenance" ("Error:メンテナンス中")|
|Connection Error |"Error : Connect Error"|
|TelNo Error|"Error:The phone number is incorrect Please enter in single-byte numbers. The hyphen (-) is not necessary." ("Error : 電話番号が正しくありません　半角数字で入力してください。ハイフン(-)は必要ありません。")|
|Invalid IP client| "Error:Payment failure" ("Error : 決済失敗")|


*** 

## 2. Credit Card Information Change Complete 

All card changes will reflect in admin  'Settlement History' logs [Example](https://gyazo.com/306021b374261813b9414f9fdc906518.png)

**Controller Name:** `PaymentController/payment_credit_change_complete`

![success credit card information change](https://gyazo.com/7fc22d78f744dbe93543b241c56f4afe.png)

*** 

<a name="failure-family">

## 3. Failure Family 

Family members can't change their credit cards as long as they're part of a family plan regardless if they are allowed or not allowed of any purchases or reservations. 

**Controller Name:** `PaymentController/failure_family`

![error message](https://gyazo.com/0e7184bb424630b49480ebf98d91b77d.png)

</a>

<br />

[Back to TOP](#top)
