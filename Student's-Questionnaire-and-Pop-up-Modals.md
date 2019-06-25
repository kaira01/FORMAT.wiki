***
## LINKS 

<a name="quest-top">

[1. Questionnaire](#questionnaire)

[2. Pop-Up Modals](#popup) 

- [Lesson Environment Check](#lesson-environment-check)

- [Request SMS authentication](#request-sms-auth)

- [Enter Authentication Number](#enter-auth-number)

</a>

***

# QUESTIONNAIRE AND POP-UP MODALS 

<br />

<a name="questionnaire">

## Questionnaire

- Since these questions are deemed necessary and important, users need to provide answers. The system will display messages that will prompt the user to answer the questions otherwise. 

<img src="https://gyazo.com/9f1d4c847f511747f47f322ad75b13f8.png" alt="quiz" width=660 />

> **Controller Name:** `RegisterController/quiz`

> **Table Name:** [users_registration_questions](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#registration-quest) &nbsp; **Columns:** `user_id, source, source_other, reason, reason_other, expectation`

| Conditions |      Display Messages |
|----------|:-------------:|
|_empty fields (Q1, Q2, Q3)_| "Please select one" ("どれか１つ選択してください。") |
|_'Other' is chosen, but no response on textarea (Q1, Q2)_|"If "Other" is selected, please enter a comment" ("その他」を選択された場合はコメントを入力してください。") |
|_'Other' is chosen, but lack answers (Q3)_|"Please select one or more." ("どれか１つ以上選択してください。") |

</a>

<br />

***
***

<br />

<a name="popup">

## Pop Up Modals

<a name="lesson-environment-check">

<br />

### Lesson Environment Check 

- The lesson environment check is performed to determine whether the devices (browser, camera and microphone) are working or not. 

- After the [registration's notice](https://github.com/kaira01/FORMAT/wiki/Student's-Registration#notice), a display dialog pops on the screen which will guide users on the next stage. 

- Since this modal is crucial for determining whether a lesson is possible or not, students can re-access it by selecting the 'lesson environment check' under the "Configuration" tab. 

<img src="https://gyazo.com/de85753dd8b4acdcf3a1592abb62a2f2.png" alt="lesson check" width=650 height=400 />

<br />
<br />

- Users only have to follow the steps and a new tab will open which will direct them here.
 
<img src="https://i.gyazo.com/b9edeea34dface4fc6d8a179d4c0d4c2.png" alt="lesson check" width=650 height=400 />

> **Controller Name:** `TestConnectController/registerConnect` &nbsp; **Routes:** `/test_connect/register-connect`

</a>

<a name="request-sms-auth">

<br />

***

<br />

### Request for SMS Authentication 

- Upon completion of the three stages of registration, users will be ask to input the correct values on both the **_country_** and the **_phone number_** fields. 

- Once they've enrolled a valid phone number (which follows their country code), they will be ask to enter the authentication number next. 

- If phone number is already registered, an error message is displayed: `"The phone number is already registered. If you would like to rejoin as a member before, please contact us from the inquiry"`

- LINKS: [Corresponding Area](http://faq.nativecamp.net/print/faq/5542?category_id=187), [About SMS Authentication](http://faq.nativecamp.net/print/faq/5789?category_id=193), [If you wish to join a family plan and do not have a mobile number](http://faq.nativecamp.net/print/faq/7945?category_id=187), [Native Camp Members Support Center](https://i.gyazo.com/281d54218f0aee173406c256ba835792.png)

<br />

<img src="https://i.gyazo.com/1a2cb69e12a27c838ca24f5b182d6e1a.png" alt="sms request" width=650 height=400>

> **Controller Name:** `RegisterController/sms_send` 

<br />

</a>

***

<a name="enter-auth-number">

<br />

### Enter Authentication Number

- If the provided phone number is correct, they will receive a confirmation number which can be use for authentication purpose.

- Naturally, inputting the right 4-digit code completes the process and proceeds the user to the search page for teachers.

- If the authentication code turns out incorrect, the display message is:`"※ Please enter the authentication code." ("※認証コードを入力してください。")`

- LINKS: [Corresponding Area](http://faq.nativecamp.net/print/faq/5542?category_id=187), [About SMS Authentication](http://faq.nativecamp.net/print/faq/5789?category_id=193), [Native Camp Members Support Center](https://i.gyazo.com/281d54218f0aee173406c256ba835792.png)

<br />

<img src="https://i.gyazo.com/560d9c9881a3f9b297ba7b8f422a4dc3.png" alt="auth number" width=650 height=400>

> **Controller Name:** `RegisterController/sms_auth` 

</a>

</a>

<br />

[Back to TOP](#quest-top)

***
