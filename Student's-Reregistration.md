
***
<a name="reregister-top">

## LINKS 

[1. Re-registration](#re-registration)

[2. Re-registration Credit Cards](#re-registration-cards)

</a>

***


<a name="re-registration">

# STUDENT'S RE-REGISTRATION 

<br>

## Re-registration/Re-enrollment Page

The re-registration or re-enrollment page allows deactivated/ withdrawn **NativeCamp** members to once again enroll and use their account given they've entered their previously used mail address and password. <sup>_(Note: Both the mail address and password must be previously enrolled in **NC** and not a new one.)_</sup>

<img src="https://i.gyazo.com/04310559860db9305be6fa8a043f59ee.png" alt="reregistration page" width=600 height=450/>

<br>

> **Controller Name:** `ReregisterController`

> **Routes:** `/reregister`

<br>

[for those who have forgotten their password](https://github.com/kaira01/FORMAT/wiki/Student's-Login-(Main-Login)#forgotten-passwords)

[Native Camp Members Support Center](https://i.gyazo.com/f448ef3cb6a0634b1d53a40baa37da05.png)

<br>

|  Mail Address Conditions  |   Display Messages |
|---	|---	|
|_mail add is empty_ | "Please fill out this field." |
|_mail add is incomplete_ |" Please enter a part following “@”. **_`<value>`_** is incomplete." |
|_mail add contains special character/s_ |"A part followed by “@” should not contain the symbol **_`<special character>`_** " |
|_mail add contains wrong/extra letters_ |"The membership registration could not be confirmed at this email address. Please confirm your email address or register as a new member here." ("このメールアドレスでは会員登録が確認できませんでした。メールアドレスをご確認いただくか、こちらから新規会員登録を行ってください。")|
|_existing mail add_ |" There is no need to rejoin. Please login from here" |


|  Password Conditions  |   Display Messages |
|---	|---	|
|_password is empty_ | "Please fill out this field." |
|_password is wrong / contains special character/s_ |" Password is incorrect." ("パスワードが正しくありません。")|


<br>

For the re-registration process, the users have to complete the reinstatement procedure to complete their account settings: 

<img src="https://i.gyazo.com/ffda4b0c7882ab71af5567d5ef443e43.png" alt="reinstatement" width=600 height=450 />

<br>
<br>

> **Controller Name:** `PaymentController/payment_credit_charge`


</a>


***
<br>

<a name="re-registration-cards">

## Re-registration Credit Cards

There are two (2) kinds of credit card for the re-enrolled users: **(Registered Credit Card and the New Credit Card)**

**<li><u>Registered Credit Card</u></li>**

<img src="https://i.gyazo.com/b86762712c9f8c113d55e3959d26a403.png" alt="registeredcard" width=600 height=450/>

<sup>(If the users agree on using the registered card, they'll only have to click the **"send"** button.)</sup>

> **Controller Name:** `PaymentController/payment_credit_charge_confirm`

<br>

_> Clicking the **"send"** button returns a Welcome Back message to the re-enrolled users._ 

<img src="https://i.gyazo.com/ca8af8220f5b7164e39b6c903c02a551.png" alt="welcome back" width=600 />


> **Controller Name:** `PaymentController/payment_credit_charge_complete`

<br>

**<li><u>New Credit Card</u></li>**

Changing the current credit card into a new one requires a new entry of card number, expiration dates and card name before the information is stored into the database. 

<img src="https://i.gyazo.com/274b1ebdbbad8c7e04b9182a6255dfcc.png" alt="newcard" width=600 height=450/>

<sup>(Choosing the new credit card [radio button](https://www.google.com/search?q=radio+button+define&oq=radio+button+define&aqs=chrome..69i57j0l5.2593j0j7&sourceid=chrome&ie=UTF-8/ "radio button define") will prompt the user to input new credit card information.)</sup>

> **Controller Name:** `PaymentController/payment_credit_change`

> **Table Name:** [payment_transactions](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#payment-transactions) &nbsp;&nbsp;&nbsp; **Columns:** `status, payment_id, response_text`

<br>

<a name="tooltip2">

:closed_lock_with_key: [Information is protected](#tooltip2/ "We are protecting personal information with SSL encryption technology. Your entry will be sent securely through the encryption process. ※ There is no concern that a third party can steal the information.") - hovering on this link opens the value of the [tooltip](https://www.google.com/search?q=tooltip+define&oq=tooltip+define&aqs=chrome.0.69i59j0l5.1983j0j4&sourceid=chrome&ie=UTF-8/ "tooltip definition" )

</a>

|  Conditions  |   Display Messages |
|---	|---	|
|_letters are written on field_ | won't display; only numeric values are allowed |
|_empty card number_ | "Please enter "card number." ("「カード番号」を入力してください。") |
|_invalid card number_ |" Please input "Card number" correctly." ("「カード番号」を正しく入力してください。") |
|_no selected MONTH for expiration date_ | "Please enter "expiration date (month)." ("「有効期限(月)」を入力してください。")|
|_no selected YEAR for expiration date_ | "Please enter "expiration date (year)." ("「有効期限(年)」を入力してください。")|
|_no selected MONTH AND YEAR for expiration date_ | "Please enter "expiration date (year)." ("「有効期限(年)」を入力してください。")|
|_credit card name is incorrect / empty/ has special chars_ | "Card name incorrect Please enter the name written on the credit card in single-byte alphabets."("カード名義が正しくありません　クレジットカードに記載されている名前を半角英字で入力してください。") |

<br>

Enrolling for a new credit card follows the same procedures as the registered credit card. Users can confirm the details before they will receive a welcome back message.  

<img src="https://i.gyazo.com/5bbf30c8edbae31273aad6e524c8ec81.png" alt="payment_credit_charge_confirm " width=600 height=450/>

> **Controller Name:** `PaymentController/payment_credit_charge_confirm` 

<br>

<img src="https://i.gyazo.com/7d2b7f21b2cbb20d53b5d984317f402a.png" alt="payment_credit_charge_complete" width=600/>

> **Controller Name:** `PaymentController/payment_credit_charge_complete`

</a>

[Back to TOP](#reregister-top)

***