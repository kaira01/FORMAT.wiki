```
//still working 

// need an individual page for some features/ tab 

```


***

<a name="back-to-top">

## LINKS 

[1. User Settings](#user-settings)
 
 - [Change Image](#change-image) 
 - [Nickname Change](#nickname-change)
 - [E-mail Address Change](#email-change)
 - [Change Password](#change-pass)
 - [Credit Information Change](#credit-info-change)
 - [Add a Coin](#add-coin)
 - [Usage Details (Web Receipt Issued)](#usage-details)
 - [Campaign Details](#campaign-details)
 - [Family Management](#family-management)

[2. Notification Setting](#notification-setting)

[3. Profile Details](#profile-details)

[4. Unsubscribed](#unsubscribed)

</a>

***
# STUDENT'S ACCOUNT SETTING 

<br />

In this page, users can view their account information and can even make some modifications. The page is divided into four (4) sections, each contains either some fields or information. 

&nbsp;&nbsp; a.) User Settings 

&nbsp;&nbsp; b.) Notification Setting
 
&nbsp;&nbsp; c.) Profile Details 

&nbsp;&nbsp; d.) Unsubscribed 

Users are allowed to update/ change/ add information on the respective fields anytime, except for the **nickname** and the **Member ID**. The nickname change requires **NativeCamp** Management's permission and the Member ID is a static field. It means that the user's member ID is for a lifetime to the extent of the program. 

<br />

<a name="user-settings">

## User Settings 

- The User Settings section consists of the users information in **Nativecamp**.

- It can be accessed in two different ways: 
   
  _a. Students can choose the 'User Setting' under the "Configuration" tab or;_

  _b. Click their photo between the word top and the number of coins._
 
-  Links are provided at the right part which will allow the users to modify/ add/ manage details. Of course, each link _(except for the nickname change)_ opens to a new tab. 

![user settings](https://gyazo.com/7f111a0454488396f7e89e8f75ab71af.png)

<br />

<a name="change-image">

**Change Photo**

- Prior to a successful upload, an image is reviewed first if it passes the checkers and if it contains error or not. In case users upload the wrong file type, the error response is `register PC cannot be uploaded. Acceptable file types: gif, jpg, png`. This will render a blank/ default photo afterwards. 

![failed photo upload](https://gyazo.com/0f757e39f58526f59fd063e94c6af932.png)

> **Controller Name:** `AccountController/changeImage`

> **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#users) &nbsp; **Column:** `image_url`

</a>

<br />

***

<a name="nickname-change">

**Nickname Change**

- A [Nickname change](https://gyazo.com/6ab29cf67e1d55d82bc4b6bc077c9682.png) will only happen once the user contacts the **NC** Management Team. 

- With that said, a link is available which will direct the user to the [Member Information Page Inquiry](https://gyazo.com/f73f31777be5ba12bb5a9c611e3f5422.png). Click [here](https://github.com/kaira01/FORMAT/wiki/Student's-CS-(Inquiry)-Page) for more information about CS/ INQUIRY.

</a>
<br />

***
<a name="email-change">

**E-mail Address Change**

- For **email address change**, it is important to understand and follow the steps correctly. Not to mention the fields have certain conditions which will display error messages for any invalid inputs. 

- LINKS: [Native Camp Members Support Center](https://gyazo.com/e648a9156525e03650853f050796dbb1.png) , [Questions](https://gyazo.com/e648a9156525e03650853f050796dbb1.png)

![Email address change](https://gyazo.com/b282c5324bcc3babc8dd2cf7ddcd04f2.png) 

> **Controller Name:** `AccountController/changeEmail &nbsp; **Routes:** `/account/change-email`

> **Table Name:** [users_email_confirms](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#email-confirm) **Columns:** `user_id, hash`  

|Conditions| Display Messages |
|:---:|--- |
|_empty fields_| "Please fill out this field"|
|_existing new mail address(新しいメールアドレス) and re-enter new email add(新しいメールアドレスを再入力)_|"The entered email address can not be used. If you have any questions please contact us. Your new email address is incorrect. The specified email address is already in use." ("入力されたメールアドレスは使用できません。ご不明点はお問い合わせよりご連絡ください。新しいメールアドレスが違います。The specified email address is already in use")|
|_current email address is used_| "The specified email address is already in use. Contact us via e-mail if you have any questions. ("ご不明点はお問い合わせよりご連絡ください。)"|
|_lack an '@' operator_|"Please include an '@' in the email address. `<value>` is missing an '@'"|
|_contains special characters_| "Please enter a part followed by 'a'. `<value>` is incomplete"|
|_mismatch fields_|"Your new email address is incorrect." ("新しいメールアドレスが違います。")|

<br />

- If the user completes the process (and there are no error warnings at all), a display message is printed. `"An email has been sent to the new address.The change is complete when you access from the URL described in the email." ("新しいアドレス宛にメールを送信しました。メール内に記載されたURLからアクセスしていただくと変更が完了となります。")`

- And clicking the e-mail address authentication URL on their email address will direct them here. Unless the link is clicked and the process is completed, the registered email will remain. 

- **Additional Note:** For added security protection, the authentication email expires within an hour. Performing changes onward will do nothing, so repetition of the whole process is very likely.

![change add complete](https://gyazo.com/13477d421583c89cae34bb083c8f6736.png)

> **Controller Name:** `AccountController/changeEmailComplete `&nbsp; **Routes:** `/account/change-email/complete`

</a>

<br />

***
<a name="change-pass">

**Change Password**

- In order to completely **change password**, conditions are set and must be strictly followed. For users who've forgot their password, they can click the [link](http://faq.nativecamp.net/print/faq/3791) that will direct them to a new page. 

![change password](https://gyazo.com/08bbfbe7b87aa4edcabb08db3c871a1c.png)

> **Controller Name:** `AccountController/changePass ` &nbsp; **Routes:** `/account/change-pass`

|Conditions| Display Messages |
|:---:|--- |
|_empty fields_| "Please fill out this field"|
|_different current password_|"The current password is different." ("現在のパスワードがちがいます。")|
|_mismatch fields_| "Passwords do not match."|
|_invalid inputs_| "A new password is required with 8-16 characters. A new password (confirmation) is required with 8-16 characters."|

<br />

If successful, a password complete dialog box will open. But if not, users can expect for one or more of the display messages above. 

![change password complete](https://gyazo.com/73bf083e2ad34c83f403c128bb33976e.png)

> **Controller Name:** `AccountController/changePassComplete `&nbsp; **Routes:** `/account/change-pass/complete`

</a>
<br />

***
<a name="credit-info-change">

**Credit Information Change**

- Changing credit card information is similar with adding a new one. Users only have to enter the required data on the fields and update the changes. 

- If all are correct, the result is success. However, any invalid inputs and mistakes will prompt the display messages below. 

![Credit-card information change](https://gyazo.com/a84849482a3a74b52ca81eb9e55900e3.png)

> **Controller Name:** `PaymentController/payment_credit_change`

> **Table Name:** [z_payment_full_logs](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#z-paymentfull-logs)   **Columns:** `password, telno`

|Columns |Display Messages|
|:---:|--- |
|_empty card number_|"Please enter "card number"." ("「カード番号」を入力してください。")|
|_incorrect card number_|"Please input "Card number" correctly." ("「カード番号」を正しく入力してください。")|
|_no chosen year_|"Please enter "expiration date (year)"." ("「有効期限(年)」を入力してください。")|
|_no chosen expiration date month_|"Please enter "expiration date (month)"." ("「有効期限(月)」を入力してください。")|
|_expired date_|"Please enter the "expiration date" correctly." ("「有効期限」を正しく入力してください。")|

<br />

If successful, the display result would be like this. Clicking the **return to the setting page** button directs the user to the account setting.

![credit change success](https://gyazo.com/7ba47b6652116c7159209aae18987262.png)

> **Controller Name:** `PaymentController/payment_credit_change_complete`  

</a>

<br />

***
<a name="add-coin">

**Add a Coin**
//add a pagination on coin history 
//use mona's sample account 

- **NativeCamp** coins are virtual money used for booking lessons. As the number of coins deplete, users can add more by buying them in which the currency is equivalent to a real life money. _(For example: yen for JPY Users)_. 

- As users spend more, the higher is the **NativeCamp** coins and the service coin they will receive. 

- LINK: [about coin](https://gyazo.com/fd5d563a553e2624556c3be2940b4013.png)

![Add coins](https://gyazo.com/1aa8487f3031b21e75fad9857235a92f.png)

> **Controller Name:** `PointsController` &nbsp; **Routes:** `/coin`

<br />

- Once the user finds a specific amount, a confirmation page will show up before a final purchase is made. If the user wishes to buy and wants to complete a purchase, a [complete coin purchase dialog](https://gyazo.com/f44d7d025596d071f060a603c4acf8d5.png) pops next.  

![coin confirm](https://gyazo.com/37266d71f064b7c02b51fe6386506be1.png)

> **Controller Name:** `PointsController/confirm` &nbsp; **Routes:** `/coin/confirm`

<br />

- However, there are certain factors (most likely the used cards) that will result to a failed settlement. If any problems occur, users won't be able to make a purchase and the total coin remains as it is. 

- The user will then be ask to return to the [credit card information change page](https://github.com/kaira01/FORMAT/wiki/Student's-Account-Setting#credit-info-change)

![failure payment](https://gyazo.com/f8be7cbb3e95358a844ca4f6cea19866.png)

> **Controller Name:** `PaymentController/failure_settlement`

</a>

<br />


***

<a name="usage-details">

**Usage Details (Web Receipt Issued)**

- For Premium Plan users, they can ask for receipts on every transaction made. _(For example: monthly payment)_ Choosing any of the following shows a virtual receipt. [Sample receipt](https://i.gyazo.com/63f1d73b2c22ca69de8ca95e52f9ec5d.png)

![Usage details (web receipts issued)](https://gyazo.com/296e8ad3fbb7d461263e1b6fa55400f7.png) 

<br />

- A Certificate of Attendance link can be seen above which contains a form field that will require valid and correct data before a virtual [certificate](https://gyazo.com/995d11a60a0779991677492c162b1f50.png) is presented. If the name field contains no value, an error message is displayed. `Please enter your address.("宛名を入力してください。")`

![certificate of attendance](https://gyazo.com/fd3d40399c74f5729a1be050937b71d1.png)

> **Controller Name:** `CertificateController` &nbsp; **Routes:** `/certificate`

<br />

- Another scenario of an error warning is when a user has not yet attended a class or haven't tried one before. 

- In the example below, a user receives an error warning after the system recognizes that he/she has not completed a Callan Method stage. The error code is `"There is still no stage of the Callan method that has been completed." ("修了したカランメソッドのStageがまだありません。")` Because of that, all fields in the form is non-editable. 

![callan error attendance](https://gyazo.com/3558d543110182cfba789db6d24939f7.png)

</a>

<br />

***

<a name="campaign-details">

**Campaign Details**

- This section consists the details of a campaign. Currently, **NC** features refer a friend campaign which encourages the users to invite their family, friends, relatives, neighbors, etc to **NativeCamp**. 

- Besides the steps on how to invite people, an invitation link and Q&A's are also presented which will further explain how the campaign works. 

![campaign invite friends ](https://gyazo.com/dad53a9dc4431dbeb47079b12d20c2e7.png)

</a>

<br />

***
<a name="family-management">

**Family Management**

- In the family management section, users can add a family member that will also use the **NativeCamp** features. With that, they will automatically become the representative. Choosing the [add family member](https://gyazo.com/26b7befad27b29794c633f6b8e21ef26.png) button will open a new page for adding a new family member. [Details of family plan are here>](https://gyazo.com/96b2d17d86b21e4a7f44a107b836ebb1.png) link is found at the upper right side which explains a lot of things about family plan. 

![Family management](https://gyazo.com/0d69773bb09e239cc8fe9ffd24885678.png) 

> **Controller Name:** `FamilyController` &nbsp; **Routes:** `/family`

</a>

</a>
<br />

***
***

<a name="notification-setting">

## Notification Setting

- In this section, users can choose between turning the notification on or off whether its an **E-mail magazine delivery, Notification of reservation lesson** or **Reservation lesson cancellation email notification**. Changing the notification status can be done anytime without having to click a link or a button. 

![notification setting](https://gyazo.com/3656c50b5ba920b2a014bfc7d9e7d43e.png)

> **Controller Name:** `AccountController`&nbsp; **Routes:** `/account`

</a>
<br />

***
***
<a name ="profile-details">

## Profile Details

- This section basically describes the users basic information such as **sex, birthday, country of citizenship and residence**. 

- Although country of citizenship and residence fields are not required, both sex and birthday fields have asterisk(*) on them which denotes that they are required items. `*The mark is a required item` cannot be empty. 

- Users also get to choose between displaying their profile publicly or privately. 

- Empty fields return error messages which will restrict the user to save changes unless data are place. If the required items contain fields, the system returns a message at the top of the page that states `"Your profile has been updated"("あなたのプロフィールが更新されました。")`. This suggests a successful update. 

![profile details](https://gyazo.com/e41f16a59f39acb2cc5ec9a2878b511d.png)

> **Controller Name:** `AccountController`&nbsp; **Routes:** `/account`

|Conditions| Display Messages|
|--- |--- |
|_empty field sex_|"Please fill out this field"|
|_empty field birthday(year, moon and day)_|"Please select an item in the list"|

</a>

<br />

***
***

<br />

<a name="unsubscribed">

## Unsubscribed

- For users who want to deactivate/ withdraw their account, simply clicking the right link will direct them to a new tab which contains some information on how to unsubscribed. To have more idea on how this works, [Procedure of Withdrawal is this>](https://github.com/kaira01/FORMAT/wiki/Student's-Account-Deactivation). 

- Whether users are thinking of taking a short or a long-term break, **NativeCamp** accepts re-enrolled user. This is a reason why a link for the **re-enrollment procedure** is available. Choosing the [Click here](http://faq.nativecamp.net/print/faq/4900) link will open a faq page instead. 

![unsubscribed](https://gyazo.com/cb93d557cc0cd34872ea3ef2819847a9.png)

> **Controller Name:** `AccountController`&nbsp; **Routes:** `/account`

</a>

<br />

[Back to TOP](#back-to-top)

***
