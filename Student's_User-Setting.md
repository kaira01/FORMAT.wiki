
***

<a name="back-to-top">

## LINKS 

<details><summary>1. User Settings</summary><p>
 
1.1 [Change Image](https://github.com/kaira01/FORMAT/wiki/Student's_Change-Image#change) 
1.2 [Nickname Change](#nickname-change)
1.3 [E-mail Address Change](https://github.com/kaira01/FORMAT/wiki/Student's_Email-Address-Change)
1.4 [Change Password](https://github.com/kaira01/FORMAT/wiki/Student's_Change-Password)
1.5 [Credit Information Change](#credit-info-change)
1.6 [Add a Coin](#add-coin)
1.7 [Usage Details (Web Receipt Issued)](#usage-details)
1.8 [Campaign Details](#campaign-details)
1.9 [Family Management](#family-management)

</p></details>

[2. Notification Setting](#notification-setting)

[3. Profile Details](#profile-details)

[4. Unsubscribed](#unsubscribed)

</a>

***
 
## 1. User Settings 

Users are allowed to update/ change/ add information on the respective fields anytime, except for the **nickname** and the **Member ID**. The nickname change requires **NativeCamp** Management's permission and the Member ID is STATIC.

![user settings](https://gyazo.com/7f111a0454488396f7e89e8f75ab71af.png)

***

1.1 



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

![campaign invite friends ](https://gyazo.com/dad53a9dc4431dbeb47079b12d20c2e7.png)

</a>


***

<a name="family-management">

**Family Management**

![Family management](https://gyazo.com/0d69773bb09e239cc8fe9ffd24885678.png) 

**Controller Name:** `FamilyController` &nbsp; **Routes:** `/family`

refer to this for more info [About Family Plan](https://github.com/kaira01/FORMAT/wiki/Student's_Account-Setting#family-management)

</a>

</a>

***

<a name="notification-setting">

## Notification Setting

![notification setting](https://gyazo.com/3656c50b5ba920b2a014bfc7d9e7d43e.png)

 **Controller Name:** `AccountController`&nbsp; **Routes:** `/account`

</a>


***

```

```
<a name ="profile-details">

## Profile Details

 `"Your profile has been updated"("あなたのプロフィールが更新されました。")`. This suggests a successful update. 

![profile details](https://gyazo.com/e41f16a59f39acb2cc5ec9a2878b511d.png)

 **Controller Name:** `AccountController`&nbsp; **Routes:** `/account`

|Conditions| Display Messages|
|--- |--- |
|_empty field sex_|"Please fill out this field"|
|_empty field birthday(year, moon and day)_|"Please select an item in the list"|

</a>

***

<a name="unsubscribed">

## Unsubscribed

![unsubscribed](https://gyazo.com/cb93d557cc0cd34872ea3ef2819847a9.png)

**Controller Name:** `AccountController` &nbsp; **Routes:** `/account`

</a>

<br />

[Back to TOP](#back-to-top)

***
