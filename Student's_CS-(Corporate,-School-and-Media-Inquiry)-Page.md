
***
## LINKS 

<a name="csm-top">

1. [Corporate Inquiry](#corporate-inquiry)

1. [School Inquiry](#school-inquiry)

1. [Media Inquiry](#media-inquiry)

1. [Form Validation](#form)

1. [Error Messages](#error)

</a>

***

<a name="corporate-inquiry">

## 1. Corporate Inquiry 

For corporate-related concerns, users can choose the [Click here for companies](https://i.gyazo.com/577808d99a4db18552ada96fc4a9d2ba.png) button found at the right side of the cs/ inquiry page. 

![Corporate](https://i.gyazo.com/a2b06f06753422dfcccf51486ad7c6ce.png)

> **Controller Name:** `CorporateController/cs` &nbsp; **Routes:** `/corporate/cs`

**Confirm the Inquiry**

![corporation confirm ](https://i.gyazo.com/96fb3f8eb01fec9293153d957c8b2de7.png)

> **Controller Name:** `CorporateController/cs_confirm` &nbsp; **Routes:** `/corporate/cs/confirm`

**Complete the Inquiry**

Completing the inquiry allows a user to receive a `notice of acceptance of inquiry` email with the content and the company name included on the mail. 

![corporation complete](https://i.gyazo.com/bb426361010a13ac8d6bb7af4ae11afa.png)

> **Controller Name:** `CorporateController/cs_complete` &nbsp; **Routes:** `/corporate/cs/complete`

> **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-%28N-to-Z%29/#users) | [corporates](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-%28A-to-M%29/#corporates)  &nbsp; **Columns:** `users.email, users.native_language2, corporates.company_name, corporates.name, corporates.url, corporates.email, corporatescontact_number, corporates.memo `

</a>

***

<a name="school-inquiry">

## 2. School Inquiry

With regard to school concerns and such, users can choose the [Click here for educational institutions](https://i.gyazo.com/7a16568a79777068208dc450c8f737b6.png) button, found below the corporate image. 

![School](https://i.gyazo.com/a2b06f06753422dfcccf51486ad7c6ce.png)

> **Controller Name:** `CorporateController/school_cs` &nbsp; **Routes:** `/school/cs`

**Confirm the Inquiry**

![School confirm ](https://i.gyazo.com/96fb3f8eb01fec9293153d957c8b2de7.png)

> **Controller Name:** `CorporateController/school_cs_confirm` &nbsp; **Routes:** `/school/cs/confirm`

**Complete the Inquiry**

Completing the inquiry allows a user to receive a `notice of acceptance of inquiry` email with the content and the company name included on the mail. 

![School complete](https://i.gyazo.com/bb426361010a13ac8d6bb7af4ae11afa.png)

> **Controller Name:** `CorporateController/school_cs_complete` &nbsp; **Routes:** `/school/cs/complete`

> **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-%28N-to-Z%29/#users) | [corporates](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-%28A-to-M%29/#corporates) &nbsp; **Columns:** `users.email, users.native_language2, corporates.company_name, corporates.name, corporates.url, corporates.email, corporates.contact_number, corporates.memo `

</a>

***

<a name="media-inquiry">

## 3. Media Inquiry 

For media personnel and media-relevant concerns, users can choose the [Media and media related people are here](https://i.gyazo.com/67f894869de63b86c8d52717c2404e1c.png) button. 

![media](https://i.gyazo.com/7d7afdf986f1ce4ab75ed8dae13a4f28.png)

> **Controller Name:** `CsController/media` &nbsp; **Routes:** `/cs/media`

**Confirm the Inquiry**

![media confirm ](https://i.gyazo.com/96fb3f8eb01fec9293153d957c8b2de7.png )

> **Controller Name:** `CsController/media_confirm` &nbsp; **Routes:** `/cs/media_confirm`

**Complete the Inquiry**

Completing the inquiry allows a user to receive a `notice of acceptance of inquiry` email with the content and the company name included on the mail. 

![media complete](https://i.gyazo.com/bb426361010a13ac8d6bb7af4ae11afa.png)

> **Controller Name:** `CsController/media_complete` &nbsp; **Routes:** `/cs/media_complete`

> **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-%28N-to-Z%29/#users) | [corporates](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-%28A-to-M%29/#corporates)  &nbsp; **Columns:** `users.email, users.native_language2, corporates.company_name, corporates.name, corporates.url, corporates.email, corporates.contact_number, corporates.memo`

</a>

***

<a name="form">

**4. Form Validation**

1. **`radiobuttons`**

   1.1 Required: `YES`

   1.2 State: `Editable`

   1.3 Allow un-selection: `YES`

   1.4 Allow single selection ONLY: `YES`
 

1. **`textbox/ textarea`**

   2.1 Required: `YES` (except for fields that have no *)

   2.2 State: `Editable`

   2.3 Maxlength: `100` (for name, URL, Reply to email address, and Reply to e-mail address (for confirmation) textbox ONLY)

   2.4 Maxlength: `20` (for phone number textbox ONLY)

   2.5 Valid Format: `email@example.com` (for email address textbox ONLY) 

   2.6 Allow letters and symbols: `NO` (for phone number textbox ONLY)

   2.7 Case Sensitive: `NO`

   2.8 Allow copy-paste of data: `YES`

1. **`button`**

   3.1 Default State: `Enabled`

   3.2 Clickable: `YES`

   3.3 should redirect to the right page/ screen

</a>

***

<a name="error">

</a>

**5. Error Messages**

| Conditions | Error Messages | 
| ---- | :----: |
| _Selection item is empty_  | Please select. (選択してください。) |
| _Your company name is empty_  |Your company name is required. Please enter. (貴社名は必須項目です。入力してください。)|
| _name is empty_ | Your name is a required item. Please enter. (お名前は必須項目です。入力してください。) |
| _Reply to email address is empty_  | Email address is a required item. Please enter. (メールアドレスは必須項目です。入力してください。) |
| _Reply to email address (for confirmation) is empty_  | Email address does not match. Please try again. (メールアドレスが一致しません。再度入力してください。) |
| _phone number is empty_  | Phone number is a required item. Please enter. (電話番号は必須項目です。入力してください。)|
| _content of inquiry is empty_  | Please enter your inquiry details. (お問い合わせ内容を入力してください。)|
| Please tell us your questions and content (ご質問やご相談内容をお聞かせ下さい) | Please enter your inquiry details. (お問い合わせ内容を入力してください。)|

<br />

[Back to TOP](#csm-top)

***

