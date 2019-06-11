
***
## LINKS 

<a name="csm-top">

[1. Corporate Inquiry](#corporate-inquiry)

[2. School Inquiry](#school-inquiry)

[3. Media Inquiry](#media-inquiry)

</a>

***

# CORPORATE, SCHOOL AND MEDIA INQUIRY

<a name="corporate-inquiry">

## Corporate Inquiry 

For corporate-related concerns, users can choose the **Click here for companies** <img src="https://i.gyazo.com/577808d99a4db18552ada96fc4a9d2ba.png" alt="company img" width=100 height=40 /> image found at the right side of the cs/ inquiry page. Clicking the image opens a form which will request the user to input valid and not empty fields before the page proceeds to the next step. 

![Corporate](https://i.gyazo.com/c0a175c4fbc7a6c077ad9fb1861b42d6.png)

> **Controller Name:** `CorporateController/cs`

> **Routes:** `/corporate/cs`


| Fields | Conditions | Display Messages | 
| ---- | ---- | ---- |
| Selection item | _empty_  | Please select. (選択してください。) |
| Your company name  | _empty_  |Your company name is required. Please enter. (貴社名は必須項目です。入力してください。)|
| name  | _empty_ | Your name is a required item. Please enter. (お名前は必須項目です。入力してください。) |
| Reply to email address | _empty_  | Email address is a required item. Please enter. (メールアドレスは必須項目です。入力してください。) |
| Reply to email address (for confirmation) | _empty_  | Email address does not match. Please try again. (メールアドレスが一致しません。再度入力してください。) |
| phone number | _empty_  | Phone number is a required item. Please enter. (電話番号は必須項目です。入力してください。)|
| content of inquiry | _empty_  | Please enter your inquiry details. (お問い合わせ内容を入力してください。)|

<br>

Users can review whether they've put exactly everything they want to inquire. If they are dissatisfied, they can either choose to **return** or to **send** the inquiry instead. 

![corporation confirm ](https://i.gyazo.com/82ac2fa9277d5c8762b175f4df9f20b8.png)

> **Controller Name:** `CorporateController/cs_confirm`

> **Routes:** `/corporate/cs/confirm`

<br>

Sending the inquiry completes the process, and they can choose **back to the top** where they will head to the corporation page.  

![corporation complete](https://i.gyazo.com/5a6d0a86a8e643cc2af1a166363ffc40.png)

> **Controller Name:** `CorporateController/cs_complete`

> **Routes:** `/corporate/cs/complete`


</a>

***
<br>

<a name="school-inquiry">

## School Inquiry

With regard to school concerns and such, users can choose the **Click here for educational institutions** <img src="https://i.gyazo.com/7a16568a79777068208dc450c8f737b6.png" alt="school img" width=100 height=40 /> image, found right below the corporate image. Same with the corporate/cs, users must fill up the required fields before they can proceed to the confirmation phase.

![School](https://i.gyazo.com/92bb9be43e40cf4d70b058856cafb861.png)

> **Controller Name:** `CorporateController/school_cs`

> **Routes:** `/school/cs`


| Fields | Conditions | Display Messages | 
| ---- | ---- | ---- |
| Selection item | _empty_  | Please select. (選択してください。) |
| Your company name  | _empty_  |Your company name is required. Please enter. (貴社名は必須項目です。入力してください。)|
| name  | _empty_ | Your name is a required item. Please enter. (お名前は必須項目です。入力してください。) |
| Reply to email address | _empty_  | Email address is a required item. Please enter. (メールアドレスは必須項目です。入力してください。) |
| Reply to email address (for confirmation) | _empty_  | Email address does not match. Please try again. (メールアドレスが一致しません。再度入力してください。) |
| phone number | _empty_  | Phone number is a required item. Please enter. (電話番号は必須項目です。入力してください。)|
| content of inquiry | _empty_  | Please enter your inquiry details. (お問い合わせ内容を入力してください。)|


<br>

Users can review whether they've put exactly everything they want to inquire. If they are dissatisfied, they can either choose to **return** or to **send** the inquiry instead. 

![School confirm ](https://i.gyazo.com/82ac2fa9277d5c8762b175f4df9f20b8.png)

> **Controller Name:** `CorporateController/school_cs_confirm`

> **Routes:** `/school/cs/confirm`

<br>

Sending the inquiry completes the process, and they can choose **back to the top** where they will head to the school page.  

![School complete](https://i.gyazo.com/5a6d0a86a8e643cc2af1a166363ffc40.png)

> **Controller Name:** `CorporateController/school_cs_complete`

> **Routes:** `/school/cs/complete`

</a>

***

<br>

<a name="media-inquiry">

## Media Inquiry 

For media personnel and media-relevant concerns, users can choose the **Media and media related people are here** <img src="https://i.gyazo.com/67f894869de63b86c8d52717c2404e1c.png" alt="media img" width=100 height=40 /> image. 

![media](https://i.gyazo.com/bb5ae0c6a2125db56c082105ae32e710.png)

> **Controller Name:** `CsController/media`

> **Routes:** `/cs/media`

| Fields | Conditions | Display Messages | 
| ---- | ---- | ---- |
| Your company name  | _empty_  |Your company name is required. Please enter. (貴社名は必須項目です。入力してください。)|
| name  | _empty_ | Your name is a required item. Please enter. (お名前は必須項目です。入力してください。) |
| Reply to email address | _empty_  | Email address is a required item. Please enter. (メールアドレスは必須項目です。入力してください。) |
| Reply to email address (for confirmation) | _empty_  | Email address does not match. Please try again. (メールアドレスが一致しません。再度入力してください。) |
| phone number | _empty_  | Phone number is a required item. Please enter. (電話番号は必須項目です。入力してください。)|
| Please tell us your questions and content | _empty_  | Please enter your inquiry details. (お問い合わせ内容を入力してください。)|

<br>

Users can review whether they've put exactly everything they want to inquire. If they are dissatisfied, they can either choose to **return** or to **send** the inquiry instead. 

![media confirm ](https://i.gyazo.com/82ac2fa9277d5c8762b175f4df9f20b8.png)

> **Controller Name:** `CsController/media_confirm`

> **Routes:** `/cs/media_confirm`

<br>

Sending the inquiry completes the process, and they can choose **back to the top** where they will head to the /mypage.  

![media complete](https://i.gyazo.com/5a6d0a86a8e643cc2af1a166363ffc40.png)

> **Controller Name:** `CsController/media_complete`

> **Routes:** `/cs/media_complete`

</a>

[Back to TOP](#csm-top)

***

