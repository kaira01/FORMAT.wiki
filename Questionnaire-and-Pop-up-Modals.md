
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
<br>

## Lesson Environment Check 

The lesson environment check is performed to determine whether the devices (browser, camera and microphone) are working or not. When all fields are labeled **'ok'**, users can start a lesson anytime. 

<img src="https://i.gyazo.com/ae3ca2b2f90731a97fa9b737972c512b.png" alt="lesson check" width=650 height=400>

> **Controller Name:** `TestConnectController/registerConnect`

> **Routes:** `/test_connect/register-connect`

</a>

<a name="request-sms-auth">

***
<br>

## Request for SMS Authentication 

Upon completion of the three stages of registration, users will be ask to input the correct values on both the **_country_** and the **_phone number_** fields. Once they've enrolled a valid phone number (which follows their country code), they will be ask to enter the authentication number next. 

<img src="https://i.gyazo.com/6346acba7b3b54e5c434bbf487910911.png" alt="sms request" width=650 height=400>

> **Controller Name:** `SmsAuthController/send`

> **Routes:** `/sms_auth/send` 

> **Table Name:** [phone_sms_auths](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables#phone-sms-auth) &nbsp;&nbsp;&nbsp; **Column:** `phone_number`

<br>

_<li>If phone number is already registered, an error message is displayed:</li>_ `"The phone number is already registered. If you would like to rejoin as a member before, please contact us from the inquiry"`

[Corresponding Area](http://drive-html-viewer.pansy.at/?state=%7B%22ids%22:%5B%22179vRCdR4YVudJgB1ybomNqTNXWc4n6Xu%22%5D,%22action%22:%22open%22,%22userId%22:%22108814499421595590720%22%7D)

[About SMS Authentication](http://drive-html-viewer.pansy.at/?state=%7B%22ids%22:%5B%221LPj90GuYSa-AgU0wIy1uwRPIoA2mxWCj%22%5D,%22action%22:%22open%22,%22userId%22:%22108814499421595590720%22%7D)

[If you wish to join a family plan and do not have a mobile number](https://i.gyazo.com/32f52dd0227f4ec11d3842a5cb881a2a.png)

[Native Camp Members Support Center](https://i.gyazo.com/f448ef3cb6a0634b1d53a40baa37da05.png)


</a>

<a name="enter-auth-number">

***
<br>

## Enter Authentication Number

If the number they've provided is correct, chances are they will receive a confirmation number which they will input before they can start a lesson. 


<img src="https://i.gyazo.com/3f3aaf1d6af0cf8bb420acdf3f4f0f77.png" alt="auth number" width=650 height=400>

> **Controller Name:** `SmsAuthController/auth`

> **Routes:** `/sms_auth/auth` 

> **Table Name:** [phone_sms_auths](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables#phone-sms-auth) &nbsp;&nbsp;&nbsp; **Column:** `auth_code`

<br>

_<li>If the authentication code turns out incorrect, the display message is:</li>_ `"※ Please enter the authentication code." ("※認証コードを入力してください。")`

[Corresponding Area](http://drive-html-viewer.pansy.at/?state=%7B%22ids%22:%5B%22179vRCdR4YVudJgB1ybomNqTNXWc4n6Xu%22%5D,%22action%22:%22open%22,%22userId%22:%22108814499421595590720%22%7D)

[About SMS Authentication](http://drive-html-viewer.pansy.at/?state=%7B%22ids%22:%5B%221LPj90GuYSa-AgU0wIy1uwRPIoA2mxWCj%22%5D,%22action%22:%22open%22,%22userId%22:%22108814499421595590720%22%7D)

[Native Camp Members Support Center](https://i.gyazo.com/f448ef3cb6a0634b1d53a40baa37da05.png)

</a>

<br>

[Back to TOP](#quest-top)

***
