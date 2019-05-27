***

# 1. Registration 

In this page, new users are required to register a valid email address and password to have a **NativeCamp** account and to enjoy its privileges. 

<a name="create-an-account">

## a. Create an Account 

The first step in having a NativeCamp`account is to fill up the necessary details on the form.
 
<br>

![account](https://i.gyazo.com/eb578af9871a744cb2319987975e2efb.png)

> **Controller Name:** register 

> **Table Name:**

> **CronJob:**

<br>

[Terms of Use](http://drive-html-viewer.pansy.at/?state=%7B%22ids%22:%5B%221-x9F1K8CogwB-CPVS-fZYD_nNkrr5gPU%22%5D,%22action%22:%22open%22,%22userId%22:%22108814499421595590720%22%7D) - describes the Terms of Use of NativeCamp program. It guides users on everything they need to know from legal concerns to lessons, usage policies, campaign and more. 

[Personal Information Handling](http://drive-html-viewer.pansy.at/?state=%7B%22ids%22:%5B%221U-VbaGq0EmPzkN29tG5SDIupcDTd5JnE%22%5D,%22action%22:%22open%22,%22userId%22:%22108814499421595590720%22%7D) - refers to the privacy policy of the company. Its scope involves the use, collection, disclosure, security and correction of personal information. Details about SSH technology and cookies are also presented. 

<br>

Every field is required of the correct format to prevent having any of these error display messages: 


| Email Address Conditions  |   Display Messages |
|---	             |---	|
|_empty email address_ | "Incorrect email address format or invalid character is entered." (Full-width characters cannot be entered). ("メールアドレスの形式が正しくないか、使用できない文字が含まれています(全角文字などは設定できません")|
|_invalid format_ | "Incorrect email address format or invalid character is entered." (Full-width characters cannot be entered). ("メールアドレスの形式が正しくないか、使用できない文字が含まれています(全角文字などは設定できません")|
|_existing account_| "The specified email address is already in use." ("指定されたメールアドレスは既に使用されています。") |

<br>


| Password Conditions  |   Display Messages |
|---	|---	|
|_empty password_ | "Please enter your password." ("パスワードを入力してください。")|
|_password is < 8_ |"Please enter a password between 8 and 16 characters." ( "パスワードは8文字以上16文字以下で入力してください")|
|_password is > 16_ |"Password must be in 8 ～16 characters." ("パスワード確認は8文字以上16文字以下で入力してください。") |

</a>


***


<a name="user-information">

## b. User Information 

After completing the first stage, the second step requires the users to input their nickname, birthdate and gender. 

![User Information](https://i.gyazo.com/2c8682e11d1e8474ffcb1ad16a7dcd00.png)

<br>

> **Controller Name:** register/profile_input

> **Table Name:**

> **CronJob:**

<br>

[Terms of Use](http://drive-html-viewer.pansy.at/?state=%7B%22ids%22:%5B%221-x9F1K8CogwB-CPVS-fZYD_nNkrr5gPU%22%5D,%22action%22:%22open%22,%22userId%22:%22108814499421595590720%22%7D) - describes the Terms of Use of NativeCamp program. It guides users on everything they need to know from legal concerns to lessons, usage policies, campaign and more. 

[Personal Information Handling](http://drive-html-viewer.pansy.at/?state=%7B%22ids%22:%5B%221U-VbaGq0EmPzkN29tG5SDIupcDTd5JnE%22%5D,%22action%22:%22open%22,%22userId%22:%22108814499421595590720%22%7D) - refers to the privacy policy of the company. Its scope involves the use, collection, disclosure, security and correction of personal information. Details about SSH technology and cookies are also presented. 

<br>

New users are requested to input values on these fields. By doing so, they won't run into any error messages and they can also proceed to the next step. Should they fail to follow the set requirements, any of these messages will display on the screen.
<br>

| Nickname Conditions  |   Display Messages |
|---	|---	|
|_nickname is empty_ | "Nickname is required."("ニックネームは必須項目です。") |
|_nickname has special characters_ |"Please enter half-width alphanumeric characters." ("半角英数字でご入力ください。") |

<br>

Both the _**birthday**_ and _**gender**_ fields require a valid and correct value otherwise the user cannot proceed to the third step of registration. 

</a>


<a name="free-trial-registration">

***

## c. Free Trial Registration

This page shows a message that gives 7-day free trial for first time users. When the user agrees to the guidelines, they can click the **next** button to start the trial. 

![free trial registration](https://i.gyazo.com/7514b75c64390f6db326fbdb3605908c.png)

> **Controller Name:** register/credit_form

> **Table Name:**

> **CronJob:**

<br>

[Terms of Use](http://drive-html-viewer.pansy.at/?state=%7B%22ids%22:%5B%221-x9F1K8CogwB-CPVS-fZYD_nNkrr5gPU%22%5D,%22action%22:%22open%22,%22userId%22:%22108814499421595590720%22%7D) - describes the Terms of Use of NativeCamp program. It guides users on everything they need to know from legal concerns to lessons, usage policies, campaign and more. 

[Personal Information Handling](http://drive-html-viewer.pansy.at/?state=%7B%22ids%22:%5B%221U-VbaGq0EmPzkN29tG5SDIupcDTd5JnE%22%5D,%22action%22:%22open%22,%22userId%22:%22108814499421595590720%22%7D) - refers to the privacy policy of the company. Its scope involves the use, collection, disclosure, security and correction of personal information. Details about SSH technology and cookies are also presented. 

<br>

In order to continue the use of NativeCamp and to enjoy its privileges, users have to enter their credit card information. All fields require a correct and valid input before the user gains access to the next stage. Failure to do so creates some error messages. 

<br>

![Credit Card Information](https://i.gyazo.com/f4381a4a40ea9ef1283813199b3821a6.png)

</a>


***

***

# 2. Login

In this page, enrolled users can now access the page with **/mypage** as the default page. Since there are different types of users (JPY, Korean and Thailand), the language of the pages might differ. 


<a name="login-foreign-users">

## Foreign Users

For Korean 

<br>

![Korean Page](https://i.gyazo.com/7a4d4a95028bae5203f349c327a0c23e.png)

> **Controller Name:** login/for_foreigners

<br>

For Thailand

<br>

![Thailand Users](https://i.gyazo.com/6d98b58dd07d014d549f03b4223fc2d7.png)

> **Controller Name:** login/for_foreigners

</a>

<br>

<a name="login-japanese-users">

## Japan Users

There are six (6) types of Japanese Users, each lands on their respective pages: 

<br>

i. Premium Paid and Free Users
![Premium Paid and Free Users](https://i.gyazo.com/20056fee99c5061b64d0213487d4e385.png)

> **Controller Name:** mypage

ii. Temporary Users
![Temporary Users](https://i.gyazo.com/942b63f3155f2364cf3287ce45322349.png)

iii. Withdrawn Users
![Withdrawn Users](https://i.gyazo.com/914107fc42f434d63818e211e4f3f343.png)

iv. Free Users
![Free Users](https://i.gyazo.com/bc7ef0269b27ed4b81fdb74ee288fb32.png)

v. Corporate Users
![Corporate Users](https://i.gyazo.com/96fc4a274911c6aab1e855352f9949c0.png)

vi. Family Users
![Family Users](https://i.gyazo.com/ef97cf5fbe28fbfb5200a9dab799f242.png)


</a>

***
***

# 3. Re-registration 

<br>

The reregistration or re-enrollment page allows previous NativeCamp members to once again enroll and use their account given they've entered their previously used mail address and password. _(Note: Both the mail address and password must be previously enrolled in NC and not a new one.)_

![Re-registration page](https://i.gyazo.com/04310559860db9305be6fa8a043f59ee.png)

<br>

> **Controller Name:** reregister

> **Table Name:**

> **CronJob:**



