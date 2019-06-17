
***

## LINKS 

<a name="quest-top">

[1. Questionnaire](#questionnaire)

[2. Lesson Environment Check](#lesson-environment-check)

[3. Request SMS authentication](#request-sms-auth)

[4. Enter Authentication Number](#enter-auth-number)

</a>

***


# QUESTIONNAIRE AND POP-UP MODALS 

<a name="questionnaire">

## Questionnaire

Since these questions are deemed necessary and important, users need to provide answers. The system will display messages that will prompt the user to answer the questions otherwise. 

![part 1 questionnaire](https://i.gyazo.com/00e657388a458ab8f8b93954dbb02702.png)

![part 2 questionnaire](https://i.gyazo.com/c3588d02e5ccde1c09e549ef57383d29.png)
> **Controller Name:** `RegisterController/quiz`

> **Table Name:** [users_registration_questions](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#registration-quest)  &nbsp;&nbsp;&nbsp; **Columns:** `id, user_id, source, source_other, reason, reason_other, expectation`

| Conditions |      Display Messages |
|----------|:-------------:|
|_empty fields (Q1, Q2, Q3)_| "Please select one" ("どれか１つ選択してください。") |
|_'Other' is chosen, but no response on textarea (Q1, Q2)_|"If "Other" is selected, please enter a comment" ("その他」を選択された場合はコメントを入力してください。") |
|_'Other' is chosen, but lack answers (Q3)_|"Please select one or more." ("どれか１つ以上選択してください。") |

</a>

<a name="lesson-environment-check">

***
<br />

## Lesson Environment Check 

The lesson environment check is performed to determine whether the devices (browser, camera and microphone) are working or not. After the [registration's notice](https://github.com/kaira01/FORMAT/wiki/Student's-Registration#notice), a display dialog pops on the screen which will guide users on the next stage. 

<img src="https://gyazo.com/de85753dd8b4acdcf3a1592abb62a2f2.png" alt="lesson check" width=650 height=400 />

<br />
<br />

_> Users only have to follow the steps and a new tab will open which will direct them here._
 
<img src="https://i.gyazo.com/b9edeea34dface4fc6d8a179d4c0d4c2.png" alt="lesson check" width=650 height=400 />

> **Controller Name:** `TestConnectController/registerConnect`

> **Routes:** `/test_connect/register-connect`

</a>

<a name="request-sms-auth">

***
<br />

## Request for SMS Authentication 

Upon completion of the three stages of registration, users will be ask to input the correct values on both the **_country_** and the **_phone number_** fields. Once they've enrolled a valid phone number (which follows their country code), they will be ask to enter the authentication number next. 

<img src="https://i.gyazo.com/1a2cb69e12a27c838ca24f5b182d6e1a.png" alt="sms request" width=650 height=400>

> **Controller Name:** `SmsAuthController/send`

> **Routes:** `/sms_auth/send` 

> **Table Name:** [phone_sms_auths](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables#phone-sms-auth) &nbsp;&nbsp;&nbsp; **Column:** `phone_number`

<br />

_<li>If phone number is already registered, an error message is displayed:</li>_ `"The phone number is already registered. If you would like to rejoin as a member before, please contact us from the inquiry"`

[Corresponding Area](http://faq.nativecamp.net/print/faq/5542?category_id=187)

[About SMS Authentication](http://faq.nativecamp.net/print/faq/5789?category_id=193)

[If you wish to join a family plan and do not have a mobile number](http://faq.nativecamp.net/print/faq/7945?category_id=187)

[Native Camp Members Support Center](https://i.gyazo.com/281d54218f0aee173406c256ba835792.png)


</a>

<a name="enter-auth-number">

***
<br />

## Enter Authentication Number

If the provided phone number is correct, they will receive a confirmation number which can be use for authentication purpose. Naturally, inputting the right 4-digit code completes the process and proceeds the user to the search page for teachers. 

<img src="https://i.gyazo.com/560d9c9881a3f9b297ba7b8f422a4dc3.png" alt="auth number" width=650 height=400>

> **Controller Name:** `SmsAuthController/auth`

> **Routes:** `/sms_auth/auth` 

> **Table Name:** [phone_sms_auths](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables#phone-sms-auth) &nbsp;&nbsp;&nbsp; **Column:** `auth_code`

<br />

_<li>If the authentication code turns out incorrect, the display message is:</li>_ `"※ Please enter the authentication code." ("※認証コードを入力してください。")`

[Corresponding Area](http://faq.nativecamp.net/print/faq/5542?category_id=187)

[About SMS Authentication](http://faq.nativecamp.net/print/faq/5789?category_id=193)

[Native Camp Members Support Center](https://i.gyazo.com/281d54218f0aee173406c256ba835792.png)

</a>

<br />

[Back to TOP](#quest-top)

***
