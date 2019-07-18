***
## LINKS 

<a name="quest-top">

1. [Registration Questionnaire](#questionnaire)

   - [Form Validation](#form)

   - [Error Messages](#error)   

1. [Pop-Up Modals](#popup) 

   - [Lesson Environment Check](#lesson-environment-check)

      - [Test Connect](#test-connect) 

      - [Form Validation](#form-lesson)
 
   - [Request SMS authentication](#request-sms-auth)

      - [Form Validation](#form-request)

   - [Enter Authentication Number](#enter-auth-number)

      - [Form Validation](#form-enter)

      - [Error Messages](#error-enter)


</a>

***

<a name="questionnaire">

## 1. Registration's Questionnaire

Users need to provide answers in order to continue with the next process. The system will display messages that will prompt the user to answer the questions otherwise. 

> **Controller Name:** `RegisterController/quiz`

> **Table Name:** [users_registration_questions](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-(N-to-Z)#registration-quest) &nbsp; **Columns:** `user_id, source, source_other, reason, reason_other, expectation`

<img src="https://gyazo.com/9f1d4c847f511747f47f322ad75b13f8.png" alt="quiz" width=660 />

***

<a name="form">

**Form Validation**

1. **`radio buttons`** 

    1.1 Required: `YES`

    1.2 State: `Editable`

    1.3 Allow un-selection: `YES`

    1.4 Allow single selection ONLY: `YES`  

1. **`texarea`**

   2.1 Required: `YES`

   2.2 Initial State: `Read Only` (except when the 'Other' radiobtn and/or checkbox is chosen)

   2.3 Maxlength: `1000`

   2.4 Allow Text wrapping: `YES`

   2.5 Allow copy-paste of data: `YES`

1. **`checkbox`** 

   3.1 Required: `YES`

   3.2 State: `Editable`

   3.3 Allow un-selection: `YES`

   3.4 Allow multiple selections: `YES`

1. **`button`** 

   4.1 Default State: `Enabled`
 
   4.2 Clickable: `YES`

   4.3 should redirect to the right page 

   4.4 Allow shortcut key: `NO`

</a>


*** 

<a name="error">

**Error Messages**

| Conditions | Error Messages |
|--- |:---:|
|_empty fields (Q1, Q2, Q3)_| "Please select one" ("どれか１つ選択してください。") |
|_'Other' is chosen, but no response on textarea (Q1, Q2)_|"If "Other" is selected, please enter a comment" ("その他」を選択された場合はコメントを入力してください。") |
|_'Other' is chosen, but lack answers (Q3)_|"Please select one or more." ("どれか１つ以上選択してください。") |

</a>

</a>

***

<a name="popup">

## 2. Pop Up Modals

<a name="lesson-environment-check">

### Lesson Environment Check 

The lesson environment check is performed to determine whether the devices (browser, camera and microphone) are working or not. After the [registration's notice](https://github.com/kaira01/FORMAT/wiki/Student's_Registration#notice), this display dialog pops on the screen. 

<img src="https://gyazo.com/ef933b9fc86fbc2db4306fe4fa742ca7.png" alt="lesson check" width=650 height=400 />
 
***
<a name="test-connect">

**Test Connect**

This page opens when the student chooses 'ok'. Browser, camera, microphones, pictures and audio are checked to determine if lessons are possible or not. 

> **Controller Name:** `TestConnectController/registerConnect` &nbsp; **Routes:** `/test_connect/register-connect`

<img src="https://i.gyazo.com/b9edeea34dface4fc6d8a179d4c0d4c2.png" alt="lesson check" width=650 height=400 />

</a>

<a name="form-lesson">

**Form Validation**

1. **`button`** 

   1.1 Default State: `Enabled`

   1.2 Clickable: `YES`

   1.3 should redirect to the right page 

1. **`links`** 

   2.1 should redirect to the right page 

   2.2 Allow opening to new page/ tab: `YES`

</a>

</a>

***

<a name="request-sms-auth">

### Request for SMS Authentication 

This will ask user for a valid phone number that follows the chosen country code. For already registered phone number, the display message would be: `"The phone number is already registered. If you would like to rejoin as a member before, please contact us from the inquiry" ("この電話番号はすでに登録されています。以前ご入会された方で再入会をご希望の場合はお問い合わせよりご連絡ください。")` 

> **Controller Name:** `RegisterController/sms_send` 

<img src="https://i.gyazo.com/1a2cb69e12a27c838ca24f5b182d6e1a.png" alt="sms request" width=650 height=400>

***

**Page Links**

- [Corresponding Area](http://faq.nativecamp.net/print/faq/5542?category_id=187)

- [About SMS Authentication](http://faq.nativecamp.net/print/faq/5789?category_id=193) 

- [If you wish to join a family plan and do not have a mobile number](http://faq.nativecamp.net/print/faq/7945?category_id=187)

- [Native Camp Members Support Center](https://github.com/kaira01/FORMAT/wiki/Student's_CS-(Inquiry)-Page)

<a name="form-request">

**Form Validation**

1. **`links`** 

   1.1 Allow opening to new pages: `YES`

   1.2 should redirect to the right page 

1. **`dropdown`** 

    2.1 Required: `YES`

    2.2 State: `Editable`

    2.3 Allow single selection ONLY: `YES`

    2.4 should have proper scrollbar implementation
  
1. **`textarea`**

    3.1 Required: `YES`

    3.2 State: `Editable`

    3.3 Maxlength: `11`

    3.4 Numeric ONLY

1. **`button`**

    4.1 Default State: `Enabled`

    4.2 Clickable: `YES`

    4.3 Allow shortcut key: `NO`

    4.4 should redirect to the right page  

</a>

</a>


***

<a name="enter-auth-number">

### Enter Authentication Number

If the provided phone number is correct, they will receive a confirmation number which can be use for authentication purpose. 

> **Controller Name:** `RegisterController/sms_auth` 

<img src="https://i.gyazo.com/560d9c9881a3f9b297ba7b8f422a4dc3.png" alt="auth number" width=650 height=400>

***

**Page Links**

- [Corresponding Area](http://faq.nativecamp.net/print/faq/5542?category_id=187)

- [About SMS Authentication](http://faq.nativecamp.net/print/faq/5789?category_id=193)

- [Native Camp Members Support Center](https://github.com/kaira01/FORMAT/wiki/Student's_CS-(Inquiry)-Page)

</a>

***

<a name="form-enter">

**Form Validation**

1. **`links`** 

   1.1 Allow opening to new tab/ page: `YES`

   1.2 should redirect to the right page

1. **`button`** 

   2.1 Default 

1. **`textarea`**

   3.1 Required: `YES`

   3.2 Maxlength: `4`

   3.3 Numeric ONLY 

   3.4 State: `Editable`

</a>

***

<a name="error-enter">

**Error Messages**

|Conditions|Error Messages|
|--- |:---:|
|_incorrect authentication code_|`"※ Please enter the authentication code." ("※認証コードを入力してください。"|
|_empty_|There is an error in the authentication number. Please check again and enter. (認証番号に誤りがあります。再度ご確認の上、入力をお願いします。)|

</a>

</a>


<br />

[Back to TOP](#quest-top)

***
