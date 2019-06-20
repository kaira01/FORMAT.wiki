
***
## LINKS 

<a name="csm-top">

[1. Corporate Inquiry](#corporate-inquiry)

[2. School Inquiry](#school-inquiry)

[3. Media Inquiry](#media-inquiry)

</a>

***

# CORPORATE, SCHOOL AND MEDIA INQUIRY

<br />

<a name="corporate-inquiry">

## Corporate Inquiry 

- For corporate-related concerns, users can choose the [Click here for companies](https://i.gyazo.com/577808d99a4db18552ada96fc4a9d2ba.png) button which is found at the right side of the cs/ inquiry page. 

- Clicking the image opens a form which will request the user to input valid and not empty fields before the page proceeds to the next step. 

![Corporate](https://i.gyazo.com/a2b06f06753422dfcccf51486ad7c6ce.png)

> **Controller Name:** `CorporateController/cs` &nbsp; **Routes:** `/corporate/cs`

| Conditions | Display Messages | 
| ---- | ---- |
| _selection item is empty_  | Please select. (選択してください。) |
| _Your company name is empty_  |Your company name is required. Please enter. (貴社名は必須項目です。入力してください。)|
| _name is empty_ | Your name is a required item. Please enter. (お名前は必須項目です。入力してください。) |
| _Reply to email address is empty_  | Email address is a required item. Please enter. (メールアドレスは必須項目です。入力してください。) |
| _Reply to email address (for confirmation)  is empty_  | Email address does not match. Please try again. (メールアドレスが一致しません。再度入力してください。) |
| _phone number is empty_  | Phone number is a required item. Please enter. (電話番号は必須項目です。入力してください。)|
| _content of inquiry is empty_ | Please enter your inquiry details. (お問い合わせ内容を入力してください。)|

<br />

- Users can review whether they've put exactly everything they want to inquire. If they are dissatisfied, they can either choose to **return** or to **send** the inquiry instead. 

![corporation confirm ](https://i.gyazo.com/96fb3f8eb01fec9293153d957c8b2de7.png)

> **Controller Name:** `CorporateController/cs_confirm` &nbsp; **Routes:** `/corporate/cs/confirm`

<br />

- Sending the inquiry completes the process, and they can choose **back to the top** where they will head to the corporation page.  

![corporation complete](https://i.gyazo.com/bb426361010a13ac8d6bb7af4ae11afa.png)

> **Controller Name:** `CorporateController/cs_complete` &nbsp; **Routes:** `/corporate/cs/complete`

> **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#users)  &nbsp; **Columns:** `email, native_language2`

> **Table Name:** [corporates](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#users)  &nbsp; **Columns:** `company_name, name, url, email, contact_number, memo`

</a>

<br />

***
***

<br />


<a name="school-inquiry">

## School Inquiry

- With regard to school concerns and such, users can choose the [Click here for educational institutions](https://i.gyazo.com/7a16568a79777068208dc450c8f737b6.png) button, found below the corporate image. Same with the corporate/cs, users must fill up the required fields before they can proceed to the confirmation phase.

![School](https://i.gyazo.com/a2b06f06753422dfcccf51486ad7c6ce.png)

> **Controller Name:** `CorporateController/school_cs` &nbsp; **Routes:** `/school/cs`

| Conditions | Display Messages | 
| ---- | ---- |
| _Selection item is empty_  | Please select. (選択してください。) |
| _Your company name is empty_  |Your company name is required. Please enter. (貴社名は必須項目です。入力してください。)|
| _name is empty_ | Your name is a required item. Please enter. (お名前は必須項目です。入力してください。) |
| _Reply to email address is empty_  | Email address is a required item. Please enter. (メールアドレスは必須項目です。入力してください。) |
| _Reply to email address (for confirmation) is empty_  | Email address does not match. Please try again. (メールアドレスが一致しません。再度入力してください。) |
| _phone number is empty_  | Phone number is a required item. Please enter. (電話番号は必須項目です。入力してください。)|
| _content of inquiry is empty_  | Please enter your inquiry details. (お問い合わせ内容を入力してください。)|

<br />

- Users can review whether they've put exactly everything they want to inquire. If they are dissatisfied, they can either choose to **return** or to **send** the inquiry instead. 

![School confirm ](https://i.gyazo.com/96fb3f8eb01fec9293153d957c8b2de7.png)

> **Controller Name:** `CorporateController/school_cs_confirm` &nbsp; **Routes:** `/school/cs/confirm`

<br />

- Sending the inquiry completes the process, and they can choose **back to the top** where they will head to the school page.  

![School complete](https://i.gyazo.com/bb426361010a13ac8d6bb7af4ae11afa.png)

> **Controller Name:** `CorporateController/school_cs_complete` &nbsp; **Routes:** `/school/cs/complete`

> **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#users)  &nbsp; **Columns:** `email, native_language2`

> **Table Name:** [corporates](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#users)  &nbsp; **Columns:** `company_name, name, url, email, contact_number, memo`

</a>
<br />

***
***

<br />

<a name="media-inquiry">

## Media Inquiry 

- For media personnel and media-relevant concerns, users can choose the [Media and media related people are here](https://i.gyazo.com/67f894869de63b86c8d52717c2404e1c.png) button which is directly below the **Click here for educational institutions** button. 

![media](https://i.gyazo.com/7d7afdf986f1ce4ab75ed8dae13a4f28.png)

> **Controller Name:** `CsController/media` &nbsp; **Routes:** `/cs/media`

| Conditions | Display Messages | 
| ---- | ---- |
| _Your company name is empty_  |Your company name is required. Please enter. (貴社名は必須項目です。入力してください。)|
| _name  is empty_ | Your name is a required item. Please enter. (お名前は必須項目です。入力してください。) |
|  (返信先メールアドレス)| _Reply to email address is empty_  | Email address is a required item. Please enter. (メールアドレスは必須項目です。入力してください。) |
| _Reply to email address (for confirmation) is empty_  | Email address does not match. Please try again. (メールアドレスが一致しません。再度入力してください。) |
| _phone number is empty_  | Phone number is a required item. Please enter. (電話番号は必須項目です。入力してください。)|
| Please tell us your questions and content (ご質問やご相談内容をお聞かせ下さい) | _empty_  | Please enter your inquiry details. (お問い合わせ内容を入力してください。)|

<br />

- Users can review whether they've put exactly everything they want to inquire. If they are dissatisfied, they can either choose to **return** or to **send** the inquiry instead. 

![media confirm ](https://i.gyazo.com/96fb3f8eb01fec9293153d957c8b2de7.png )

> **Controller Name:** `CsController/media_confirm` &nbsp; **Routes:** `/cs/media_confirm`

<br />

- Sending the inquiry completes the process, and they can choose **back to the top** where they will head to the [main page](https://github.com/kaira01/FORMAT/wiki/Student's-Main-Page).  

![media complete](https://i.gyazo.com/bb426361010a13ac8d6bb7af4ae11afa.png)

> **Controller Name:** `CsController/media_complete` &nbsp; **Routes:** `/cs/media_complete`

> **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#users)  &nbsp; **Columns:** `email, native_language2`

> **Table Name:** [corporates](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#users)  &nbsp; **Columns:** `company_name, name, url, email, contact_number, memo`

</a>

<br />

[Back to TOP](#csm-top)

***

