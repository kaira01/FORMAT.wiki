
***
<a name="reregister-top">

## LINKS 

[1. Re-registration](#re-registration)

[2. Re-registration Credit Cards](#re-registration-cards)

</a>

***


<a name="re-registration">

# STUDENT'S RE-REGISTRATION 

<br />

## Re-registration/Re-enrollment Page

- The re-registration or re-enrollment page allows deactivated/ withdrawn **NativeCamp** members to once again enroll and use their account given they've entered their previously used mail address and password.

- However, both the mail address and password must be previously enrolled in **NC** and not a new one. 

- LINKS: [for those who have forgotten their password](https://github.com/kaira01/FORMAT/wiki/Student's-Login-(Main-Login)#forgotten-passwords) , [Native Camp Members Support Center](https://gyazo.com/a2475f49dd7b1d8bbe3d33e87e9e1f79.png)

<img src="https://i.gyazo.com/737faaf6fdc8a23c95ded1908f90bbfd.png" alt="reregistration page" width=600 height=450/>

> **Controller Name:** `ReregisterController` &nbsp; **Routes:** `/reregister`

> **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables#users) &nbsp; **Columns:** `email, password, status, fail_flg`

<br />

|  Mail Address Conditions  |   Display Messages |
|---	|---	|
|_empty field_ | "Please fill out this field." |
|_incomplete_ |" Please enter a part following “@”. **_`<value>`_** is incomplete." |
|_contains special character/s_ |"A part followed by “@” should not contain the symbol **_`<special character>`_** " |
|_contains wrong/extra letters_ |"The membership registration could not be confirmed at this email address. Please confirm your email address or register as a new member here." ("このメールアドレスでは会員登録が確認できませんでした。メールアドレスをご確認いただくか、こちらから新規会員登録を行ってください。")|
|_existing mail address_ |" There is no need to rejoin. Please login from here" ("再入会の必要がありません。こちらからログインしてください。") |


|  Password Conditions  |   Display Messages |
|---	|---	|
|_empty field_ | "Please fill out this field." |
|_contains wrong/ special character(s)_ |" Password is incorrect." ("パスワードが正しくありません。")|

<br />


***

- For the re-registration process, the users have to complete the reinstatement procedure to complete their account settings: 

<img src="https://i.gyazo.com/91503912fe4c2aac2450256d9424d302.png" alt="reinstatement" width=600 height=450 />

> **Controller Name:** `PaymentController/payment_credit_charge`

> **Table Name:** [z_payment_full_logs](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables#z-paymentfull-logs) &nbsp; **Columns:** `telno, money`

<br />

</a>

***
***

<br />

<a name="re-registration-cards">

## Re-registration Credit Cards

- There are two (2) kinds of credit card for the re-enrolled users: **(Registered Credit Card and the New Credit Card)**

**<u>1. Registered Credit Card</u>**

<img src="https://i.gyazo.com/7a5545ca3dbd6e8a766e9e210fb2a2e0.png" alt="registeredcard" width=600 height=450/>

> **Controller Name:** `PaymentController/payment_credit_charge_confirm`

> **Table Name:** [z_payment_full_logs](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables#z-paymentfull-logs) &nbsp; **Columns:** `cardnumber`

<br />

- Clicking the **"send"** button returns a Welcome Back message to the re-enrolled users. 

<img src="https://i.gyazo.com/cdd0168d8ecb8a49ff48f1ea649dfa47.png" alt="welcome back" width=600 />

> **Controller Name:** `PaymentController/payment_credit_charge_complete`

<br />

**<u>2. New Credit Card</u>**

- Changing the current credit card into a new one requires a new entry of card number, expiration dates and card name before the information is stored into the database. 

<a name="tooltip2">

- :closed_lock_with_key: [Information is protected](#tooltip2/ "We are protecting personal information with SSL encryption technology. Your entry will be sent securely through the encryption process. ※ There is no concern that a third party can steal the information.") (hovering on this link opens the value of the tooltip.) 

</a>

<br />

<img src="https://i.gyazo.com/3ef794936b836d75cd373618ca290375.png" alt="newcard" width=600 height=450/>

> **Controller Name:** `PaymentController/payment_credit_change`

> **Table Name:** [z_payment_full_logs](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables#z-paymentfull-logs) &nbsp; **Columns:** `password, telno`

|  Conditions|  Display Messages |
|:---:	|---  |
|_empty credit card number (クレジットカード番号)_ | "Please enter "card number." ("「カード番号」を入力してください。") |
|_invalid credit card number (クレジットカード番号)_ |" Please input "Card number" correctly." ("「カード番号」を正しく入力してください。") |
|_no selected EXPIRATION date MONTH (有効期限　月)_ | "Please enter "expiration date (month)." ("「有効期限(月)」を入力してください。")|
|_no selected YEAR (年) for expiration date_ | "Please enter "expiration date (year)." ("「有効期限(年)」を入力してください。")|
|_no selected EXPIRATION date MONTH (有効期限　月) and YEAR (年)_ | "Please enter "expiration date (year)." ("「有効期限(年)」を入力してください。")|
|_credit card name (クレジットカード名義) is incorrect / empty/ has special chars_ | "Card name incorrect Please enter the name written on the credit card in single-byte alphabets."("カード名義が正しくありません　クレジットカードに記載されている名前を半角英字で入力してください。") |

<br />

- Enrolling for a new credit card follows the same procedures as the registered credit card. 

- Users can confirm the details before they will receive a welcome back message. 

- And, of course, it's very important that they have written the correct credit card information. 

<img src="https://i.gyazo.com/7a5545ca3dbd6e8a766e9e210fb2a2e0.png" alt="payment_credit_charge_confirm " width=600 height=450/>

> **Controller Name:** `PaymentController/payment_credit_charge_confirm` 

> **Table Name:** [z_payment_full_logs](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables#z-paymentfull-logs) &nbsp; **Columns:** `cardnumber`

<br />

<img src="https://i.gyazo.com/cdd0168d8ecb8a49ff48f1ea649dfa47.png" alt="payment_credit_charge_complete" width=600/>

> **Controller Name:** `PaymentController/payment_credit_change_complete`

</a>

<br />

[Back to TOP](#reregister-top)

***