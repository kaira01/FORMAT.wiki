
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

***
<a name="user-settings">

## User Settings 

<br />

The User Settings section consists of the users information in **Nativecamp**. Links are provided at the left part which will allow the users to modify/ add/ manage details. Of course, each link _(except for the nickname change)_ opens to a new tab. 

![user settings](https://gyazo.com/7f111a0454488396f7e89e8f75ab71af.png)

<br />

<a name="change-image">

**Change Photo**

Prior to a successful upload, an image is check first if it passes the checkers and if it contains error or not. In case users upload the wrong file type, the error response is `register PC cannot be uploaded. Acceptable file types: gif, jpg, png`. This will render a blank/ default photo afterwards. 

![failed photo upload](https://gyazo.com/0f757e39f58526f59fd063e94c6af932.png)

> **Controller Name:** `AccountController/`

> **Routes:** `/account`

</a>


***

<a name="nickname-change">

**Nickname Change**

A [Nickname change](https://gyazo.com/6ab29cf67e1d55d82bc4b6bc077c9682.png) will only happen once the user contacts the **NC** Management Team. With that said, a link is available which will direct the user to the [Member Information Page Inquiry](https://gyazo.com/f73f31777be5ba12bb5a9c611e3f5422.png). Click [here](https://github.com/kaira01/FORMAT/wiki/CS-(Inquiry)) for more information about CS/ INQUIRY.


</a>

***
<a name="email-change">

**E-mail Address Change**

For **email address change**, it is important to understand and follow the steps correctly. Not to mention the fields have certain conditions which will display error messages for any invalid inputs.

![Email address change](https://gyazo.com/b282c5324bcc3babc8dd2cf7ddcd04f2.png) 

> **Controller:** `AccountController/changeEmail`

> **Routes:** `/account/change-email`

[Native Camp Members Support Center](https://gyazo.com/e648a9156525e03650853f050796dbb1.png) &nbsp;&nbsp;&nbsp; AND &nbsp;&nbsp;&nbsp; [Questions](https://gyazo.com/e648a9156525e03650853f050796dbb1.png) 

|Conditions| Display Messages |
|:---:|--- |
|_empty fields_| "Please fill out this field"|
|_existing new mail address(新しいメールアドレス) and re-enter new email add(新しいメールアドレスを再入力)_|"The entered email address can not be used. If you have any questions please contact us. Your new email address is incorrect. The specified email address is already in use." ("入力されたメールアドレスは使用できません。ご不明点はお問い合わせよりご連絡ください。新しいメールアドレスが違います。The specified email address is already in use")|
|_current email address is used_| "The specified email address is already in use. Contact us via e-mail if you have any questions. ("ご不明点はお問い合わせよりご連絡ください。)"|
|_lack an '@' operator_|"Please include an '@' in the email address. `<value>` is missing an '@'"|
|_contains special characters_| "Please enter a part followed by 'a'. `<value>` is incomplete"|
|_mismatch fields_|"Your new email address is incorrect." ("新しいメールアドレスが違います。")|

<br />

_If the user completes the process (and there are no error warnings at all), a display message is printed._ `"An email has been sent to the new address.The change is complete when you access from the URL described in the email." ("新しいアドレス宛にメールを送信しました。メール内に記載されたURLからアクセスしていただくと変更が完了となります。")`


_And clicking the e-mail address authentication URL on their email address will direct them here. Unless the link is clicked and the process is completed, the registered email will remain. **Additional Note:** For added security protection, the authentication email expires within an hour. Performing changes onward will do nothing, so repetition of the whole process is very likely._

![change add complete](https://gyazo.com/13477d421583c89cae34bb083c8f6736.png)


</a>

***
<a name="change-pass">

**Change Password**

In order to completely **change password**, conditions are set and must be strictly followed. 

![change password](https://gyazo.com/08bbfbe7b87aa4edcabb08db3c871a1c.png)

> **Controller Name:** `AccountController/changePass `

> **Routes:** `/account/change-pass`

For users who've forgot their password, they can click the [link](http://faq.nativecamp.net/print/faq/3791) that will direct them to an inquiry page. 

|Conditions| Display Messages |
|:---:|--- |
|_empty fields_| "Please fill out this field"|
|_different current password_|"The current password is different." ("現在のパスワードがちがいます。")|
|_mismatch fields_| "Passwords do not match."|
|_invalid inputs_| "A new password is required with 8-16 characters. A new password (confirmation) is required with 8-16 characters."|

<br />

If successful, a password complete dialog box will open. But if not, users can expect for one or more of the display messages above. 

![change password complete](https://gyazo.com/73bf083e2ad34c83f403c128bb33976e.png)

> **Controller Name:** `AccountController/changePassComplete `

> **Routes:** `/account/change-pass/complete`

 
</a>

***
<a name="credit-info-change">

**Credit Information Change**

Changing credit card information is similar with adding a new one. Users only have to enter the required data on the fields and update the changes. If all are correct, the result is success. However, any invalid inputs and mistakes will prompt the display messages below. 

![Credit-card information change](https://gyazo.com/a84849482a3a74b52ca81eb9e55900e3.png)

> **Controller Name:** `PaymentController/payment_credit_change`

|Columns |Display Messages|
|:---:|--- |
|_empty card number_|"Please enter "card number"." ("「カード番号」を入力してください。")|
|_incorrect card number_|"Please input "Card number" correctly." ("「カード番号」を正しく入力してください。")|
|_no chosen year_|"Please enter "expiration date (year)"." ("「有効期限(年)」を入力してください。")|
|_no chosen expiration date month_|"Please enter "expiration date (month)"." ("「有効期限(月)」を入力してください。")|
|_expired date_|"Please enter the "expiration date" correctly." ("「有効期限」を正しく入力してください。")|

<br />

If successful, the display result would be like this:

![credit change success](https://gyazo.com/7ba47b6652116c7159209aae18987262.png)

> **Controller Name:** `PaymentController/payment_credit_change_complete`

Clicking the **return to the setting page** button directs the user to the account setting.  

</a>

***
//continue from here
<a name="add-coin">

**Add a Coin**

**NativeCamp** coins are virtual money used for booking lessons. As the number of coins deplete, users can add more by buying them in which the currency is equivalent to a real life money. _(For example: yen for JPY Users)_. As users spend more, the higher is the **NativeCamp** coins and the service coin they will receive. 

![Add coins](https://gyazo.com/1aa8487f3031b21e75fad9857235a92f.png) 

/user/coin/confirm

![coin confirm](https://gyazo.com/37266d71f064b7c02b51fe6386506be1.png)

![completed coin purchase dialog](https://gyazo.com/f44d7d025596d071f060a603c4acf8d5.png)


/payment/failure_settlement

![failure payment](https://gyazo.com/f8be7cbb3e95358a844ca4f6cea19866.png)

If the presented credit card number turns out a failure, a settlement failure occurs which will ask the user to return to the [credit card information change page](https://github.com/kaira01/FORMAT/wiki/#credit-info-change)

</a>


***

<a name="usage-details">

**Usage Details**

![Usage details (web receipts issued)](https://gyazo.com/296e8ad3fbb7d461263e1b6fa55400f7.png) 

![sample receipt](https://i.gyazo.com/63f1d73b2c22ca69de8ca95e52f9ec5d.png)

![certificate of attendance](https://gyazo.com/fd3d40399c74f5729a1be050937b71d1.png)

![certificate of attendace-top](https://gyazo.com/f51bfdb0e2048522cbd4d1d4f3cac952.png)

![certificate of attendance-bottom](https://i.gyazo.com/4c96675fa4d77c92f6393b3dc4cbf246.png)

![callan error attendance](https://gyazo.com/3558d543110182cfba789db6d24939f7.png)

error code ("There is still no stage of the Callan method that has been completed.")("修了したカランメソッドのStageがまだありません。")

</a>


***

<a name="campaign-details">

**Campaign Details**

![Click here for campaign details top](https://gyazo.com/9d20e4776ee35b94827d7ed84f0f5784.png)  

![Click here for campaign details bottom](https://gyazo.com/cfa384d46a11295a59905752829caabc.png)

</a>


***
<a name="family-management">

**Family Management**

![Family management](https://gyazo.com/0d69773bb09e239cc8fe9ffd24885678.png) 

//details of family plan are here>

/plan/family

//add family 

![add family member](https://gyazo.com/26b7befad27b29794c633f6b8e21ef26.png)

</a>

</a>


***
<a name="notification-setting">

## Notification Setting

In this section, users can choose between turning the notification on or off whether its an **E-mail magazine delivery, Notification of reservation lesson** or **Reservation lesson cancellation email notification**. Changing the notification status can be done anytime without having to click a link or a button. 

![notification setting](https://gyazo.com/3656c50b5ba920b2a014bfc7d9e7d43e.png)

> **Controller Name:** `AccountController`

> **Routes:** `/account`

</a>

***

<a name ="profile-details">

## Profile Details

This section basically describes the users basic information such as **sex, birthday, country of citizenship and residence**. Although country of citizenship and residence fields are not required, both sex and birthday fields have asterisk(*) on them which denotes that they are required items. `*The mark is a required item` cannot be empty. Users also get to choose between displaying their profile publicly or privately. 

![profile details](https://gyazo.com/e41f16a59f39acb2cc5ec9a2878b511d.png)

> **Controller Name:** `AccountController`

> **Routes:** `/account`

Empty fields return error messages which will restrict the user to save changes unless data are place. If the required items contain fields, the system returns a message at the top of the page that states `"Your profile has been updated"`. This denotes a successful update. 

|Conditions| Display Messages|
|:---:|--- |
|_empty field sex_|"Please fill out this field"|
|_empty field birthday(year, moon and day)_|"Please select an item in the list"|

</a>

***

<a name="unsubscribed">

## Unsubscribed

For users who want to deactivate/ withdraw their account, simply clicking the right link will direct them to a new tab which contains some information on how to unsubscribed. To have more idea on how this works, [Procedure of Withdrawal is this>](https://github.com/kaira01/FORMAT/wiki/Account-Deactivation). Whether users are thinking of taking a short or a long-term break, **NativeCamp** accepts re-enrolled user. This is a reason why a link for the **re-enrollment procedure** is available. Choosing the [Click here](http://faq.nativecamp.net/print/faq/4900) link will open a faq page instead . 

![unsubscribed](https://gyazo.com/cb93d557cc0cd34872ea3ef2819847a9.png)

> **Controller Name:** `AccountController`

> **Routes:** `/account`

</a>


[Back to TOP](#back-to-top)

***



