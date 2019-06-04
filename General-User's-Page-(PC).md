***

#  STUDENT'S REGISTRATION

In order to start lessons, new users are highly advised to register and have a **NativeCamp** account. Registering allows them to login the next time they will use the program. Registration consists of three (3) steps:

&nbsp; &nbsp; a. Create an Account 

&nbsp; &nbsp; b. User Information 

&nbsp; &nbsp; c. Free Trial Registration 

Completing these stages will make a new user an official **NC** student. 


<a name="create-an-account">

## a. Create an Account 

The first step in having a **NativeCamp** account is to fill up the necessary details on the form.
 
<br>

![account](https://i.gyazo.com/94cf533fda1998cc32e675d8a32836ee.png)

> **Controller Name:** `RegisterController/create_account` 

> **Routes:** `/register`

>  [Table ](https://github.com/kaira01/FORMAT/wiki/Tables#users)


<br>

[Native Camp Terms of Use](http://drive-html-viewer.pansy.at/?state=%7B%22ids%22:%5B%221-x9F1K8CogwB-CPVS-fZYD_nNkrr5gPU%22%5D,%22action%22:%22open%22,%22userId%22:%22108814499421595590720%22%7D) &nbsp;&nbsp;&nbsp; AND &nbsp;&nbsp;&nbsp;&nbsp;[About Personal Information Handling](http://drive-html-viewer.pansy.at/?state=%7B%22ids%22:%5B%221U-VbaGq0EmPzkN29tG5SDIupcDTd5JnE%22%5D,%22action%22:%22open%22,%22userId%22:%22108814499421595590720%22%7D) 

_<li>Every field is required of the correct format to prevent having any of these error display messages:</li>_


| Mail Address Conditions  |   Display Messages |
|---	             |---	|
|_empty mail address_ | "The format of email address is incorrect or contains invalid characters (double-byte characters cannot be set." ("メールアドレスの形式が正しくないか、使用できない文字が含まれています(全角文字などは設定できません)")|
|_invalid format_ | "Incorrect email address format or invalid character is entered." (Full-width characters cannot be entered). ("メールアドレスの形式が正しくないか、使用できない文字が含まれています(全角文字などは設定できません")|
|_existing account_| "The specified email address is already in use." ("指定されたメールアドレスは既に使用されています。") |
|_mail add and email add(confirm) does not match_| "Email address (for confirmation) does not match." ("メールアドレス（確認用）が一致しません。") |

| Password Conditions  |   Display Messages |
|---	             |---	|
|_empty password_ | "Please enter your password." ("パスワードを入力してください。")|
|_password is < 8_ |"Please enter a password between 8 and 16 characters." ( "パスワードは8文字以上16文字以下で入力してください")|
|_password is > 16_ |"Password must be in 8 ～16 characters." ("パスワード確認は8文字以上16文字以下で入力してください。") |
|_password has special characters_ |"Please enter your password in half-width alphanumeric characters." ("パスワードは半角英数字で入力してください。") |
|_password(confirm) is empty_ |"Password (for confirmation) is a required item. Please enter. ("パスワード（確認用）は必須項目です。入力してください。")|
|_password and password(confirm) does not match_| "Passwords do not match." ("パスワードが一致しません。") |



<br>

</a>

***

<a name="user-information">

## b. User Information 

After completing the first stage, the second step requires the users to input their desired nickname, birthdate and gender. 

![User Information](https://i.gyazo.com/2c8682e11d1e8474ffcb1ad16a7dcd00.png)

<br>

> **Controller Name:** `RegisterController/profile_input` 

> **Routes:** `/register/user_info`

> [Table](https://github.com/kaira01/FORMAT/wiki/Tables#users)

<br>

&nbsp; [Terms of Service](http://drive-html-viewer.pansy.at/?state=%7B%22ids%22:%5B%221-x9F1K8CogwB-CPVS-fZYD_nNkrr5gPU%22%5D,%22action%22:%22open%22,%22userId%22:%22108814499421595590720%22%7D) &nbsp;&nbsp;&nbsp; AND &nbsp;&nbsp;&nbsp;&nbsp;[Handling of Personal Information](http://drive-html-viewer.pansy.at/?state=%7B%22ids%22:%5B%221U-VbaGq0EmPzkN29tG5SDIupcDTd5JnE%22%5D,%22action%22:%22open%22,%22userId%22:%22108814499421595590720%22%7D) 

_<li>New users are requested to input values on these fields. By doing so, they won't run into any error messages and they can also proceed to the next step. Should they fail to follow the set requirements, any of these messages will display on the screen.</li>_

| Nickname Conditions  |   Display Messages |
|---	|---	|
|_nickname is empty_ | "Nickname is required."("ニックネームは必須項目です。") |
|_nickname has special character/s_ |"Please enter half-width alphanumeric characters." ("半角英数字でご入力ください。") |

<br>

Both the _**birthday**_ and _**gender**_ fields are "<u>REQUIRED</u>" otherwise the user can't proceed to the third step of registration. 

</a>


<a name="free-trial-registration">

***

## c. Free Trial Registration

This page shows a message that gives 7-day free trial for first time users. When the user agrees to the guidelines, they can click the **next** button to start the trial. 

![free trial registration](https://i.gyazo.com/7514b75c64390f6db326fbdb3605908c.png)

> **Controller Name:** `RegisterController/credit_form` 

> **Routes:** `/register/credit`


<br>

[Terms of Use](http://drive-html-viewer.pansy.at/?state=%7B%22ids%22:%5B%221-x9F1K8CogwB-CPVS-fZYD_nNkrr5gPU%22%5D,%22action%22:%22open%22,%22userId%22:%22108814499421595590720%22%7D) 

In order to continue using **NativeCamp** and to enjoy its privileges, users have to enter their credit card information. All fields require a correct and valid input before the user gains access to the next stage. 

<br>

![Credit Card Information](https://i.gyazo.com/f4381a4a40ea9ef1283813199b3821a6.png)

> **Controller Name:** `RegisterController/credit_form_process` 

> **Routes:** `/register/credit`

> [Table](https://github.com/kaira01/FORMAT/wiki/Tables#z-paymentfull-logs)

<br>

| Conditions  |   Display Messages |
|---	|---	|
|_credit card number wrong format_ | "Please input "Card Number" correctly." ("「カード番号」を正しく入力してください。") |
|_expired date_ |"Please enter "expiry date" correctly." ("「有効期限」を正しく入力してください。") |
|_card name incorrect / empty / has special chars_ |" Card name incorrect. Please enter the name written on the credit card in single-byte alphabets" ("カード名義が正しくありません　クレジットカードに記載されている名前を半角英字で入力してください。") |

<br>

[Terms and Conditions](http://drive-html-viewer.pansy.at/?state=%7B%22ids%22:%5B%221-x9F1K8CogwB-CPVS-fZYD_nNkrr5gPU%22%5D,%22action%22:%22open%22,%22userId%22:%22108814499421595590720%22%7D) &nbsp;&nbsp;&nbsp; AND &nbsp;&nbsp;&nbsp;&nbsp;[Personal Information Protection Policy](http://drive-html-viewer.pansy.at/?state=%7B%22ids%22:%5B%221U-VbaGq0EmPzkN29tG5SDIupcDTd5JnE%22%5D,%22action%22:%22open%22,%22userId%22:%22108814499421595590720%22%7D) 

<br>

<a name="tooltip1">

:closed_lock_with_key: [Information is protected](#tooltip1/ "We are protecting personal information with SSL encryption technology. Your entry will be sent securely through the encryption process. ※ There is no concern that a third party can steal the information.") - hovering on this link opens the value of the [tooltip](https://www.google.com/search?q=tooltip+define&oq=tooltip+define&aqs=chrome.0.69i59j0l5.1983j0j4&sourceid=chrome&ie=UTF-8/ "tooltip definition" )

</a>

<br>

- [x] **I agree** - by ticking this, the user can continue and can register for free for 7 days. 

<br>

_<li>The screenshot below provides an information as to why users have to input their credit card information:</li>_

![Why enter credit card information](https://i.gyazo.com/c34554743527b175e3b533df1a9f6335.png)

<br>

After completing the three stages, these messages will display: 

![notice to user](https://i.gyazo.com/6442772a591509e2c4e0b8494506cc3e.png )  
> **Controller Name:** `RegisterController/notice_to_user` 


![registration complete](https://i.gyazo.com/7bab5ece94a0378d8d1f88bb519e2e76.png)
> **Controller Name:** `RegisterController/complete` 


***
</a>

<a name="notice">

## d. Notices

Before user can gain access on his/her page, notices are displayed first. 

<img src="https://i.gyazo.com/d1b60311e7c9b52cd14bbb7c4b297bee.png" align=left width=450>

<br>
<br>
<br>

:arrow_forward: _Bonus coins are awarded for first-time users which they can use for booking a lesson. Clicking the **"ok"** button proceeds the user to the next notice_

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

<img src="https://i.gyazo.com/b719b3dc6ca7c3de64acb39dd2dbebd4.png" align=left width=450>

<br>
<br>
<br>

:arrow_forward: _This is the introductory message for the first-time users. It also explains the process, so users will gain idea on what **NC** is about_

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>


Following that, users will be ask to answer few questions. This is when [Questionnaire](https://github.com/kaira01/FORMAT/wiki/General-User's-Page-(PC)#questionnaire) comes next. 

</a>

***
***

# STUDENT'S LOGIN

<a name="main-login">

## a. Main Login

This is the main login page which will ask a user for a valid mail address and password before an entry to **NC**. Same with the registration page, there are certain conditions to meet first.

![login page](https://i.gyazo.com/55c90413139eee2babaeb59032569760.png)

<br>

> **Controller Name:** `LoginController`

> **Routes:** `/login`

>  [Table ](https://github.com/kaira01/FORMAT/wiki/Tables#users)

           
<br>

_<li>The following displays the important conditions which will allow the users to gain access on their account.</li>_ 

| Mail address Conditions  |   Display Messages |
|---	|---	|
|_address is empty_ | "Please fill out this field." |
|_address is incomplete /inexisting /wrong format_ |"There is an error in the email address or password") |

| Password Conditions  |   Display Messages |
|---	|---	|
|_password is empty_ | "Please fill out this field." |
|_password is wrong / incorrect_ |"There is an error in the email address or password" |

<br>

 - [x] **login automatically from now** on allows the system to remember the user's credentials whereas it won't do anything when it's not ticked. 

<br>


***

<a name="forgotten-passwords">

_<li>For users who have forgotten their passwords, a link is provided which will be directed in here</li>_
![forgot password](https://i.gyazo.com/24e9631f7a661c9ced59a431680bb24d.png)
> **Controller Name:** `ForgotController`

>  [Table ](https://github.com/kaira01/FORMAT/wiki/Tables#users)

<br>

| Conditions  |   Display Messages |
|---	|---	|
|_mail address format is incorrect_ | "The format of the e-mail address is incorrect or contains invalid characters." |
|_inexisting account_ |"The account was not found in the information entered. Please check again.") |

<br>

_<li>By clicking the **send** button, users will proceed to the forgot/sent page.</li>_ 
![forgot sent](https://i.gyazo.com/019d67d8430e35cf7734e5961cb2eebc.png)
> **Controller Name:** `ForgotController/sent`

<br>

_<li>The user needs to check his/her email for a message that has the activation link. Clicking the link will proceeds the user to a new page in which a new password is required.</li>_
![forgot change pass](https://i.gyazo.com/bed9da58e71bf157bf1e9c9015d74832.png)

<br>

_<li>If there are mistakes on the new password or password confirmation, the system returns this output</li>_
![forgot activate](https://i.gyazo.com/4d128619af31a6befdcaf2c850968196.png)
> **Controller Name:** `ForgotController/activated`

> **Routes:** `/forgot/activate/:code`

<br>

_<li>Else, the user completes the process of having a new password</li>_
![forgot complete](https://i.gyazo.com/675f4fdf795431674749d421a1dd6890.png)
> **Controller Name:** `ForgotController/complete`

<br>

</a>

***

[Native Camp Members Support Center](https://i.gyazo.com/f448ef3cb6a0634b1d53a40baa37da05.png)

<br>

Inputting the correct mail address and clicking the **send** button will trigger a response from the system, allowing the user to receive a send only mail from **NativeCamp's** management team. Following the instructions will allow the user to retrieve his/her account and continue the use of the program. 

<br>

_<li>For users who have forgotten their mail address, a link is provided which will be directed in here</li>_

![forgot mail address](https://i.gyazo.com/f448ef3cb6a0634b1d53a40baa37da05.png)
> **Controller Name:** `CsController`

> **Routes:** `/cs/*`

<br>

***

This is the customer service/inquiry page that will help the users answer their questions. Clicking any of the links will direct the users to a new page which will prompt them to write their concerns. _(Refer to the example below)_

![member inquiry](https://i.gyazo.com/bb54cbb30785b12a99868fb12854b7d1.png)

&nbsp; &nbsp; _<sup>* This page will show up when the <u>About registration</u> link is click. *</sup>_


***
</a>

<a name="login-foreign-users">

## b. Foreign Users

In this page, enrolled users can now access the page with _/mypage_ as the default page. Since there are different types of users (for example: JPY, Korean and Thailand), the language of the pages might differ. After successful registration, these pages are the first things they'll see. 


&nbsp; &nbsp; **For Korean:**

<br>

![Korean Page](https://i.gyazo.com/9f423576d726f9baa161afa9b91cc047.png)

> **Controller Name:** `LoginController/for_foreigners`

> **Routes:** `/login`

<br>

&nbsp; &nbsp; **For Thailand:**

<br>

![Thailand Users](https://i.gyazo.com/2127ec07c4ef35f880545111ff5fdf12.png)

> **Controller Name:** `LoginController/for_foreigners`

> **Routes:** `/login`

</a>

<br>

***

<a name="login-japanese-users">

## c. Japan Users

On the other hand, there are **_six (6)_** types of Japanese Users, each lands on their respective pages: 

<br>

&nbsp; &nbsp; **`i. Premium Paid and Free Users`** goes directly to /mypage which will allow them to search for teacher. Go to [User's Homepage](https://github.com/kaira01/FORMAT/wiki/General-User's-Page-(PC)#banners) for more details. 

![Premium Paid and Free Users](https://i.gyazo.com/ba7bfed2c2e03e3d8a5b062a351f1b3f.png)

> **Controller Name:** `MyPageController`

> **Routes:** `/mypage`


***

<br>

 &nbsp; &nbsp; **`ii. Temporary Users`** go to Temporary Registration Page. By clicking the **Continue to Register** button and following the steps, users can complete the registration. 

![Temporary Users](https://i.gyazo.com/520062d9d139d1d7b4ef7177f8b015b1.png)

***

<br>

&nbsp; &nbsp; **`iii. Withdrawn Users`** won't be able to login. They've unsubscribe with the program, but they can still rejoin and continue using **NC**. Know more about account deactivation [here](https://github.com/kaira01/FORMAT/wiki/General-User's-Page-(PC)#account-deactivation). 

![Withdrawn Users](https://i.gyazo.com/fe82388fbfbc9573992aaff42f89acd9.png)

<br>

Here are some factors that users have to be mindful of: 

<li>Even if you are withdrawn once, it is possible to inherit your previous account information and rejoin. (一度退会された方でも、以前のアカウント情報を引き継いで再入会することが可能です)</li>

<li>When rejoining, data such as user information at the time of withdrawal, coins, lesson history, chat history, word book, favorites etc. will be inherited. (再入会の際は、退会時点のユーザー情報、コイン、レッスン履歴、チャット履歴、単語帳、お気に入り等のデータが引き継がれます)</li>

<li>After the re-enrollment procedure, it will be the monthly settlement date starting from the re-enrollment date. (再入会手続き以降は、再入会日を起点とした月額決済日となります)</li>

***

<br>

&nbsp; &nbsp; **`iv. Free Users`** can enjoy a free lesson, but with a limited amount of coins. 

![Free Users](https://i.gyazo.com/4fa4352a9f737ebcb3116163502bcff1.png)

> **Controller Name:** `MyPageController`

> **Routes:** `/mypage`


***

<br>

&nbsp; &nbsp; **`v. Corporate Users`** are enrolled by their company/school and can take lessons recommended to them. The representative often have the authority in most things. Additionally, he/she will pay on the user's behalf. 

![Corporate Users](https://i.gyazo.com/99026c10aa2411c6aed9bb57b30caeac.png)

> **Controller Name:** `MyPageController`

> **Routes:** `/mypage`

***

<br>

&nbsp; &nbsp; **`vi. Family Users`** are usually included on a family plan and has one representative who will pay on their behalf. 

![Family Users](https://i.gyazo.com/31c9d043ac34f54160ec33d2db1efd24.png)

> **Controller Name:** `MyPageController`

> **Routes:** `/mypage`

</a>


***
***

<a name="account-deactivation">

# ACCOUNT DEACTIVATION/ WITHDRAWAL 

## a. Steps on Withdrawing Account 

Deactivating account follows some steps. Here are the important things that users have to follow: 

1. There are two ways to land on the deactivation page.: 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; a. First, users can visit the **"Configuration"** tab and click the User Setting or;

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; b. click their image found at the upper right side

2. Either way, they will be directed to the account settings.

3. At the bottom page, they will found this. 

![procedure of withdrawal](https://i.gyazo.com/9df66c7a5b2b17241c8fd4cadc4c23a9.png)


4. Following that, users will have to choose between leaving **NC** or an "**Advance Withdrawal Procedure**" instead

![leave NC](https://i.gyazo.com/e8f67654a8c05424877dc5999849ff95.png)
> **Controller Name:** `AccountDeactivationController/pre_confirm`

> **Routes:** `/account/deactivation/pre_confirm`

> [Table](https://github.com/kaira01/FORMAT/wiki/Tables#users)

<br>

:email: [Contact Us Here](https://i.gyazo.com/f448ef3cb6a0634b1d53a40baa37da05.png) 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; a. Choosing the **"Consider a little more"** button returns the user to /mypage. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; b. Choosing the "**Advance Withdrawal Procedure**" button pops up this message.

![advance withdrawal](https://i.gyazo.com/4591d2fa870b8595feb74b45260d0628.png)
> **Controller Name:** `AccountDeactivationController`

> **Routes:** `/account/deactivation`

> [Table](https://github.com/kaira01/FORMAT/wiki/Tables#users-deactivation-enquates)


5. Clicking the **"Withdraw"** button will pop up a display message: 

![complete withdrawal](https://i.gyazo.com/c04581f6c777f93c0dbfbe749f0eaf67.png)
> **Controller Name:** `AccountDeactivationController/complete`

> **Routes:** `/account/deactivation/complete/*`

<br>

Before users can withdraw, they can decide whether to enroll on a campaign or proceed to the withdrawal procedure. Clicking the **join a campaign** button will complete the operation of campaign. 

![notice before withdrawal](https://i.gyazo.com/bb0f9ef2f19b4bb449e9f7818d7b54c9.png)


![deactivation campaign](https://i.gyazo.com/8caefa0bad78a8591f57521ad6a6fefc.png)
> **Controller Name:** `AccountDeactivationController/campaign_complete`

> **Routes:** `/account/deactivation/campaign_complete`

</a>

***
***

<a name="re-registration">

# STUDENT'S RE-REGISTRATION 

<br>

## a. Re-registration/Re-enrollment Page

The re-registration or re-enrollment page allows previous **NativeCamp** members to once again enroll and use their account given they've entered their previously used mail address and password. <sup>_(Note: Both the mail address and password must be previously enrolled in **NC** and not a new one.)_</sup>

![Re-registration page](https://i.gyazo.com/04310559860db9305be6fa8a043f59ee.png)

<br>

> **Controller Name:** `ReregisterController`

> **Routes:** `/reregister`

>  [Table ](https://github.com/kaira01/FORMAT/wiki/Tables#users)


|  Mail Address Conditions  |   Display Messages |
|---	|---	|
|_mail add is empty_ | "Please fill out this field." |
|_mail add is incomplete_ |" Please enter a part following “@”. **_`<value>`_** is incomplete." |
|_mail add contains special character/s_ |"A part followed by “@” should not contain the symbol **_`<special character>`_** " |
|_mail add contains wrong/extra letters_ |"The membership registration could not be confirmed at this email address. Please confirm your email address or register as a new member here." |
|_existing mail add_ |" There is no need to rejoin. Please login from here" |

|  Password Conditions  |   Display Messages |
|---	|---	|
|_password is empty_ | "Please fill out this field." |
|_password is wrong / contains special character/s_ |" Password is incorrect." |

<br>

[for those who have forgotten their password](#forgotten-passwords)

[Native Camp Members Support Center](https://i.gyazo.com/f448ef3cb6a0634b1d53a40baa37da05.png)

<br>

For the re-registration process, the users have to complete the reinstatement procedure to complete their account settings: 

![reinstatement](https://i.gyazo.com/ffda4b0c7882ab71af5567d5ef443e43.png)

<br>

There are two (2) kinds of credit card for the re-enrolled users: **(Registered Credit Card and the New Credit Card)**

**<li>Registered Credit Card</li>**

![registered credit card](https://i.gyazo.com/b86762712c9f8c113d55e3959d26a403.png)


<sup>(If the users agree on using the registered card, they'll only have to click the next button.)</sup>

<br>

**<li>New Credit Card</li>**

![new credit card](https://i.gyazo.com/274b1ebdbbad8c7e04b9182a6255dfcc.png)

<a name="tooltip2">

:closed_lock_with_key: [Information is protected](#tooltip2/ "We are protecting personal information with SSL encryption technology. Your entry will be sent securely through the encryption process. ※ There is no concern that a third party can steal the information.") - hovering on this link opens the value of the [tooltip](https://www.google.com/search?q=tooltip+define&oq=tooltip+define&aqs=chrome.0.69i59j0l5.1983j0j4&sourceid=chrome&ie=UTF-8/ "tooltip definition" )

</a>

<sup>(Clicking the new credit card [radio button](https://www.google.com/search?q=radio+button+define&oq=radio+button+define&aqs=chrome..69i57j0l5.2593j0j7&sourceid=chrome&ie=UTF-8/ "radio button define") will prompt the user to input new credit card information.)</sup>


</a>

***
***

# QUESTIONNAIRE AND POP-UP MODALS 

<a name="questionnaire">

## a. Questionnaire

Since these questions are deemed necessary and important, users need to provide answers. The system will display messages that will prompt the user to answer the questions otherwise. 

![part 1 questionnaire](https://i.gyazo.com/00e657388a458ab8f8b93954dbb02702.png)

![part 2 questionnaire](https://i.gyazo.com/c3588d02e5ccde1c09e549ef57383d29.png)
> **Controller Name:** `RegisterController/quiz`

> [Table](https://github.com/kaira01/FORMAT/wiki/Tables#users)

</a>

<a name="lesson-environment-check">
<br>

## b. Lesson Environment Check 

The lesson environment check is performed to determine whether the devices (browser, camera and microphone) are working or not. When all fields are labeled **'ok'**, users can start a lesson anytime. 

![lesson environment check ](https://i.gyazo.com/ae3ca2b2f90731a97fa9b737972c512b.png)

> **Controller Name:** `TestConnectController/registerConnect`

> **Routes:** `/test_connect/register-connect`

</a>

<a name="request-sms-auth">

<br>

## c. Request for SMS Authentication 

Upon completion of the three stages of registration, users will be ask to input the correct values on both the **_country_** and the **_phone number_** fields. Once they've enrolled a valid phone number (which follows their country code), they will be ask to enter the authentication number next. 

![request sms auth](https://i.gyazo.com/6346acba7b3b54e5c434bbf487910911.png)

> **Controller Name:** `SmsAuthController/send`

> **Routes:** `/sms_auth/send` 

> [Table](https://github.com/kaira01/FORMAT/wiki/Tables#phone-sms-auth)

_<li>If phone number is already registered, an error message is displayed:</li>_ `"The phone number is already registered. If you would like to rejoin as a member before, please contact us from the inquiry"`

<br>

[Corresponding Area](http://drive-html-viewer.pansy.at/?state=%7B%22ids%22:%5B%22179vRCdR4YVudJgB1ybomNqTNXWc4n6Xu%22%5D,%22action%22:%22open%22,%22userId%22:%22108814499421595590720%22%7D)

[About SMS Authentication](http://drive-html-viewer.pansy.at/?state=%7B%22ids%22:%5B%221LPj90GuYSa-AgU0wIy1uwRPIoA2mxWCj%22%5D,%22action%22:%22open%22,%22userId%22:%22108814499421595590720%22%7D)

[If you wish to join a family plan and do not have a mobile number](https://i.gyazo.com/32f52dd0227f4ec11d3842a5cb881a2a.png)

[Native Camp Members Support Center](https://i.gyazo.com/f448ef3cb6a0634b1d53a40baa37da05.png)




</a>

<a name="enter-auth-number">

<br>

## d. Enter Authentication Number

If the number they've provided is correct, chances are they will receive a confirmation number which they will input before they can start a lesson. 

![enter auth number](https://i.gyazo.com/3f3aaf1d6af0cf8bb420acdf3f4f0f77.png)
> **Controller Name:** `SmsAuthController/auth`

> **Routes:** `/sms_auth/auth` 


_<li>If the authentication code turns out incorrect, the display message is:</li>_ `"※ Please enter the authentication code." ("※認証コードを入力してください。")`

<br>

[Corresponding Area](http://drive-html-viewer.pansy.at/?state=%7B%22ids%22:%5B%22179vRCdR4YVudJgB1ybomNqTNXWc4n6Xu%22%5D,%22action%22:%22open%22,%22userId%22:%22108814499421595590720%22%7D)

[About SMS Authentication](http://drive-html-viewer.pansy.at/?state=%7B%22ids%22:%5B%221LPj90GuYSa-AgU0wIy1uwRPIoA2mxWCj%22%5D,%22action%22:%22open%22,%22userId%22:%22108814499421595590720%22%7D)

[Native Camp Members Support Center](https://i.gyazo.com/f448ef3cb6a0634b1d53a40baa37da05.png)


</a>


***

***

# ANNOUNCEMENTS

<a name="normal-announcements">

## a. Normal Announcements 

If there are announcements, they are usually displayed here and can be :heavy_check_mark: **mark as read** whenever the user wants. 

![announce](https://i.gyazo.com/1b917342c7d04d0038d0369b1d26d1e4.png)

> **Controller Name:** `AnnounceController/allRead`

> [Table 1](https://github.com/kaira01/FORMAT/wiki/Tables#announces) `JOIN` [Table 2](https://github.com/kaira01/FORMAT/wiki/Tables#notifications-read)

</a>

<a name="important-announcements">

## b. Important Announcements 

![important announcement](https://i.gyazo.com/c716e3f683c7fbea32527721849ce0f6.png)

</a>


***

***

<a name="banners">

# User's Page

## a. Banners

As of May 28,2019 4:36 PM (Philippines Standard Time), there are 8 banners, four of which are campaigns. 

&nbsp; **_i. Regular Banners_**

![family plan](https://i.gyazo.com/843755ebf563321b6044db3c6e5c8f8d.png) 

<br>

![e station](https://i.gyazo.com/89f12cd832d6338ef537367f450a4cef.png)

<br>

![side by side ](https://i.gyazo.com/28e889347cedf646d7fa3818ef2606f7.png)

<br>

![let's go kids](https://i.gyazo.com/0c862d699bb7bc8dab9188fa1d7ce96d.png)

<br>

***

&nbsp; **_ii. Campaign Banners_**


![coin campaign](https://i.gyazo.com/5441569cd2201f9c0616fdf205a02e32.png)

<br>

![popular teacher campaign](https://i.gyazo.com/eaac46f7d44de9fdfd80eda80ff7922b.png)

<br>

![global lesson campaign ](https://i.gyazo.com/95858510e4ae7fbb0000797087315615.png)

<br>

![invite friends campaign](https://i.gyazo.com/dbc23d91a7d9e67b068f17bb07b6bba2.png)

</a>

<a name="search-teacher">

## b. Search Teacher 

This is where students can search for available teachers. Results are filtered based on the chosen criteria. Teacher's status are also displayed which will help the students decide eventually. 

![search teacher](https://i.gyazo.com/360a3b7535c53287a0fae5c1ae19110f.png)
> **Controller Name:** `MyPageController/teacherReserveList'`

> **Routes:** `/mypage/teacherReserveList/*`



</a>