
***
<a name="reregister-top">

## LINKS 

1. [Re-registration](#re-registration)

1. [Re-registration Credit Cards](#re-registration-cards)

</a>

***

<a name="re-registration">

# STUDENT'S RE-REGISTRATION 


## 1. Re-registration/Re-enrollment Page

The re-registration or re-enrollment page allows deactivated/ withdrawn **NativeCamp** members to once again enroll and use their account given they've entered their previously used mail address and password. Accessing it requires users to click the **Re-enrollment** button located at the login page. 

<img src="https://i.gyazo.com/737faaf6fdc8a23c95ded1908f90bbfd.png" alt="reregistration page" width=600 height=450/>

> **Controller Name:** `ReregisterController` &nbsp; **Routes:** `/reregister`

> **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-%28N-to-Z%29/#users) &nbsp; **Columns:** `id, email, password, status, settlement_currency_id, fail_flg`

**Page Links** 

- [for those who have forgotten their password](https://github.com/kaira01/FORMAT/wiki/Student's_Login-&-Logout#forgotten-passwords) 

- [Native Camp Members Support Center](https://gyazo.com/a2475f49dd7b1d8bbe3d33e87e9e1f79.png)

**Field Conditions**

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


***

For the re-registration process, the users have to complete the reinstatement procedure to complete their account settings: 

<img src="https://i.gyazo.com/91503912fe4c2aac2450256d9424d302.png" alt="reinstatement" width=600 height=450 />

> **Controller Name:** `PaymentController/payment_credit_charge`

> **Table Name:** [z_payment_full_logs](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-%28N-to-Z%29/#z-paymentfull-logs) &nbsp; **Columns:** `ip, telno, money`

</a>


***

<a name="re-registration-cards">

## 2. Re-registration Credit Cards

There are two (2) kinds of credit card for the re-enrolled users: **(Registered Credit Card and the New Credit Card)**

**<u>Registered Credit Card</u>**

<img src="https://i.gyazo.com/7a5545ca3dbd6e8a766e9e210fb2a2e0.png" alt="registeredcard" width=600 height=450/>

> **Controller Name:** `PaymentController/payment_credit_charge_confirm`

> **Table Name:** [z_payment_full_logs](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-%28N-to-Z%29/#z-paymentfull-logs) &nbsp; **Columns:** `cardnumber`

<br />

### Success 

If the card is not a fail one, a Welcome Back message to the re-enrolled users will be on display next. 

<img src="https://i.gyazo.com/cdd0168d8ecb8a49ff48f1ea649dfa47.png" alt="welcome back" width=600 />

> **Controller Name:** `PaymentController/payment_credit_charge_complete`


***
### Fail

However, when it's a fail card, this would be the expected display: 

<img src ="https://gyazo.com/7630ee8fdada5d0d40580bcc4e6a6133.png" alt="fail card" width=600 />

> **Controller Name:** `PlanController/plan_list`

Proceeding will open a new page that will let the users choose between registration or stopping the billing. 

<img src="https://gyazo.com/c70c7cd6bfd30eb83c5854b8b69c9547.png" alt ="fail steps" width=600 />

> **Controller Name:** `PlanController/change`

**Page Links**

- [Click here for details on how to stop billing](https://gyazo.com/4064582db969959138a78a25c36f3c21.png) 

> **Controller Name:** `PlanController/deactivate`

- [Registration of premium plan is this](https://gyazo.com/df1fc4e196622ce1c344c4ec7b60513f.png)

> **Controller Name:** `PlanController/premium`

- [Free Trial View Details>](https://gyazo.com/cae4aa2aaab4a2bf04a768e868c0e743.png)

> **Controller Name:** `PlanController/trial`

- [Premium Plan View Details>](https://gyazo.com/0e76c31ee2e458f561cdccb5618f3bd2.png)

> **Controller Name:** `PlanController/premium`

- [Family Plan View Details>](https://gyazo.com/b1e18683868c7430fd390b76a4fd9dea.png)

> **Controller Name:** `PlanController/family`

***

**<u>New Credit Card</u>**

Changing the current credit card into a new one requires a new entry of card number, expiration dates and card name before the information is stored into the database. 

<img src="https://i.gyazo.com/3ef794936b836d75cd373618ca290375.png" alt="newcard" width=600 height=450/>

> **Controller Name:** `PaymentController/payment_credit_change`

> **Table Name:** [z_payment_full_logs](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-%28N-to-Z%29/#z-paymentfull-logs) &nbsp; **Columns:** `password, telno`

**Tooltip info**

<a name="tooltip2">

- :closed_lock_with_key: [Information is protected](#tooltip2/ "We are protecting personal information with SSL encryption technology. Your entry will be sent securely through the encryption process. ※ There is no concern that a third party can steal the information.") (hovering on this link opens the value of the tooltip.) 

</a>

**Field Conditions**

|  Conditions|  Display Messages |
|:---:	|---  |
|_empty credit card number_ | "Please enter "card number." ("「カード番号」を入力してください。") |
|_invalid credit card number_ |" Please input "Card number" correctly." ("「カード番号」を正しく入力してください。") |
|_no selected EXPIRATION date MONTH_ | "Please enter "expiration date (month)." ("「有効期限(月)」を入力してください。")|
|_no selected YEAR for expiration date_ | "Please enter "expiration date (year)." ("「有効期限(年)」を入力してください。")|
|_no selected EXPIRATION date MONTH and YEAR_ | "Please enter "expiration date (year)." ("「有効期限(年)」を入力してください。")|
|_credit card name is incorrect / empty/ has special chars_ | "Card name incorrect Please enter the name written on the credit card in single-byte alphabets."("カード名義が正しくありません　クレジットカードに記載されている名前を半角英字で入力してください。") |

| Other Conditions|  Display Messages |
|:---:	|---  |
|Failure Order| "Error:Payment Failure" ("Error:決済失敗")|
|Under Maintenance|"Error:Under Maintenance" ("Error:メンテナンス中")|
|Connection Error |"Error : Connect Error"|
|CardNumber Error|"Error:Card number incorrect Please enter in single-byte numbers. The hyphen (-) is not necessary." ("Error : カード番号が正しくありません　半角数字で入力してください。ハイフン(-)は必要ありません。")|
|TelNo Error|"Error:The phone number is incorrect Please enter in single-byte numbers. The hyphen (-) is not necessary." ("Error : 電話番号が正しくありません　半角数字で入力してください。ハイフン(-)は必要ありません。")|
|Username Error|"Error:Please enter your name as it appears on your credit card." ("Error:クレジットカードに記載されている名前を半角英字で入力してください。")|
|Invalid IP client| "Error:Payment failure" ("Error : 決済失敗")|

Enrolling for a new credit card follows the same procedures as the registered credit card. Users can confirm the details before they will receive a welcome back message. 

<img src="https://i.gyazo.com/7a5545ca3dbd6e8a766e9e210fb2a2e0.png" alt="payment_credit_charge_confirm " width=600 height=450/>

> **Controller Name:** `PaymentController/payment_credit_charge_confirm` 

> **Table Name:** [z_payment_full_logs](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-%28N-to-Z%29/#z-paymentfull-logs) &nbsp; **Columns:** `cardnumber`

<img src="https://i.gyazo.com/cdd0168d8ecb8a49ff48f1ea649dfa47.png" alt="payment_credit_charge_complete" width=600/>

> **Controller Name:** `PaymentController/payment_credit_change_complete`

</a>

<br />

[Back to TOP](#reregister-top)

***