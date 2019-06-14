***
<a name="back-to-top">

## LINKS 

[1. Create an Account](#create-an-account)

[2. User Information](#user-information)

[3. Free Trial Registration](#free-trial-registration)

[4. Notices](#notice)

</a>

***


#  STUDENT'S REGISTRATION

In order to start a lesson, new users are highly advised to register and have a **NativeCamp** account. Registering allows them to login the next time they will use the program. The registration consists of three (3) important steps:

&nbsp; &nbsp; a. Create an Account 

&nbsp; &nbsp; b. User Information 

&nbsp; &nbsp; c. Free Trial Registration 

Completing these stages (without any issues or mistakes) will make a new user an official **NC** student. 



<a name="create-an-account">

## Create an Account 

The initial step in having a **NativeCamp** account is to fill up the necessary details on the 'create an account' form.
 
<br>

<img src="https://i.gyazo.com/cca24a9d162aaa40fd0cccb0f3776245.png" alt="create account" width=700 height=500 />

> **Controller Name:** `RegisterController/create_account` 

> **Routes:** `/register`

>  **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables#users)  &nbsp;&nbsp;&nbsp;  

> |  Methods/Functions | Affected Columns |
> | ------------- |:-------------:|
> |check action to use| password, email |
> |check for duplicate email address| id, status |
> |in case of temporary registration even if duplicates, leave only the email address and prepare for overwriting| email, password, api_token |
> |get user id| id, nickname, birthday, gender, password, settlement_currency_id|
> |get timezone id| id, email, created, platform, nickname, gender, birthday, password, settlement_currency_id, native_language2|
> |determine if campaign_code is friend referral| referral_id|
> |check if campaign master exists and is valid| campaign_id|
> |check when email exists or not| native_language2, created, password|
> |removed update all emails and add  functionality| id, password|
> |update user data with campaign code| campaign_id, id|
> |validates user| email, password, monthly_payment, api_token|
> |updates user's platform to SPLP| id |
> |updates user's platform to PCLP| platform, id |


<br>

[Native Camp Terms of Use](http://drive-html-viewer.pansy.at/?state=%7B%22ids%22:%5B%221-x9F1K8CogwB-CPVS-fZYD_nNkrr5gPU%22%5D,%22action%22:%22open%22,%22userId%22:%22108814499421595590720%22%7D) &nbsp;&nbsp;&nbsp; AND &nbsp;&nbsp;&nbsp;&nbsp;[About Personal Information Handling](http://drive-html-viewer.pansy.at/?state=%7B%22ids%22:%5B%221U-VbaGq0EmPzkN29tG5SDIupcDTd5JnE%22%5D,%22action%22:%22open%22,%22userId%22:%22108814499421595590720%22%7D) 

_<li>Every field follows specific formats that must be followed otherwise these display messages will hinder the user to the next step.</li>_


| Mail Address (メールアドレス) Conditions  |   Display Messages |
|---	             |---	|
|_empty mail address_ | "The format of email address is incorrect or contains invalid characters (double-byte characters cannot be set." ("メールアドレスの形式が正しくないか、使用できない文字が含まれています(全角文字などは設定できません)")|
|_invalid format_ | "Incorrect email address format or invalid character is entered." (Full-width characters cannot be entered). ("メールアドレスの形式が正しくないか、使用できない文字が含まれています(全角文字などは設定できません")|
|_existing account_| "The specified email address is already in use." ("指定されたメールアドレスは既に使用されています。") |
|_mail add and email add(confirm) does not match_| "Email address (for confirmation) does not match." ("メールアドレス（確認用）が一致しません。") |


| Password (パスワード) Conditions  |   Display Messages |
|---	             |---	|
|_empty password_ | "Please enter your password." ("パスワードを入力してください。")|
|_password is < 8_ |"Please enter a password between 8 and 16 characters." ( "パスワードは8文字以上16文字以下で入力してください")|
|_password is > 16_ |"Password must be in 8 ～16 characters." ("パスワード確認は8文字以上16文字以下で入力してください。") |
|_password has special characters_ |"Please enter your password in half-width alphanumeric characters." ("パスワードは半角英数字で入力してください。") |
|_password(confirm) is empty_ |"Password (for confirmation) is a required item. Please enter. ("パスワード（確認用）は必須項目です。入力してください。")|
|_password and password(confirm) does not match_| "Passwords do not match." ("パスワードが一致しません。") |

</a>

***
<br>

<a name="user-information">

## User Information 

Following that, the second step requires the users to input their desired nickname, birthdate and gender (all are strongly required and still follows some formats). 

<img src="https://i.gyazo.com/2c8682e11d1e8474ffcb1ad16a7dcd00.png" alt="user information" width=700 height=500 />

<br>

> **Controller Name:** `RegisterController/profile_input` 

> **Routes:** `/register/user_info`

> **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables#users)

> |  Conditions  |   Columns |
> | ------------- |:-------------:|
> |check if user is already registered| parent_id, charge_flg |
> |gets user's data| parent_id, charge_flg |
> |if status is not yet 1 (member)| nickname, birthday, gender  |
> |in the case of internal IP, add something that TEST can be found at the beginning of the name| nickname, id, gender, birthday |

> **Table Name:** [payments](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#payments) 

> |  Condition  |   Columns |
> | ------------- |:-------------:|
> |check if user has card authorization| user_id, form_type |






<br>

&nbsp; [Terms of Service](http://drive-html-viewer.pansy.at/?state=%7B%22ids%22:%5B%221-x9F1K8CogwB-CPVS-fZYD_nNkrr5gPU%22%5D,%22action%22:%22open%22,%22userId%22:%22108814499421595590720%22%7D) &nbsp;&nbsp;&nbsp; AND &nbsp;&nbsp;&nbsp;&nbsp;[Handling of Personal Information](http://drive-html-viewer.pansy.at/?state=%7B%22ids%22:%5B%221U-VbaGq0EmPzkN29tG5SDIupcDTd5JnE%22%5D,%22action%22:%22open%22,%22userId%22:%22108814499421595590720%22%7D) 

_<li>These fields are crucial for the user's information and can be used for future references. That is a reason why users need to be certain and accurate with their inputs. Any mistakes render the following display messages that will, again, restrict them to take the next step.</li>_

| Nickname Conditions  |   Display Messages |
|---	|---	|
|_empty field_ | "Nickname is required."("ニックネームは必須項目です。") |
|_contains special character/s_ |"Please enter half-width alphanumeric characters." ("半角英数字でご入力ください。") |

<br>

Apparently, both the _**birthday**_ and _**gender**_ fields are also "<u>REQUIRED</u>" otherwise proceeding to the next step will be unlikely. 

</a>

***

<br>

<a name="free-trial-registration">

## Free Trial Registration

This page shows a 7-day free trial message for first time users. When they agree with all the presented guidelines, they can click the **next** button to start the trial. 

<img src="https://i.gyazo.com/7514b75c64390f6db326fbdb3605908c.png" alt="user information" width=700 height=500 />

> **Controller Name:** `RegisterController/credit_form` 

> **Routes:** `/register/credit`


<br>

[Terms of Use](http://drive-html-viewer.pansy.at/?state=%7B%22ids%22:%5B%221-x9F1K8CogwB-CPVS-fZYD_nNkrr5gPU%22%5D,%22action%22:%22open%22,%22userId%22:%22108814499421595590720%22%7D) 

In order to continue using **NativeCamp** and to enjoy more or all of its privileges, users have to enter their credit card information. Since this page contains important and sensitive details, conditions are set that will guide users and will give them insight especially if mistakes are made. 

<br>

![Credit Card Information](https://i.gyazo.com/f4381a4a40ea9ef1283813199b3821a6.png)

> **Controller Name:** `RegisterController/credit_form_process` 

> **Routes:** `/register/credit`

> **Table Name:** [z_payment_full_logs](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables#z-paymentfull-logs) 

> |  Conditions  |   Columns |
> | ------------- |:-------------:|
> |register with credit card| cardnumber, expyy, expmm, username, money |
> |card holder's name to UPPERCASE| username |

> **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables#users) 

> |  Conditions  |   Columns |
> | ------------- |:-------------:|
> |set user id| id|
> |check user id session| id, hash16|
> |create payment transaction| id, hash16|
> |get user's data| email, id, parent_id, charge_flg|
> |check if user's already registered| parent_id, charge_flg|



> **Table Name:** [payments](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables#payments) 

> |  Conditions  |   Columns |
> | ------------- |:-------------:|
> |check if user has card authorization| user_id, form_type |

> **Table Name:** [payment_transactions](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#payment-transactions) 

> |  Condition  |   Columns |
> | ------------- |:-------------:|
> |register with credit card| password |

> **Table Name:** [z_payment_succeeded](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#zpayment-success) 

> |  Condition  |   Columns |
> | ------------- |:-------------:|
> |register with credit card| clientip |

<br>

|  Conditions  |   Display Messages |
|---	|---	|
|_letters are written on field_| won't display; only numeric values are allowed |
|_empty card number_ | "Please enter "card number." ("「カード番号」を入力してください。") |
|_invalid card number_ |" Please input "Card number" correctly." ("「カード番号」を正しく入力してください。") |
|_no selected MONTH for expiration date_ | "Please enter "expiration date (month)." ("「有効期限(月)」を入力してください。")|
|_no selected YEAR for expiration date_ | "Please enter "expiration date (year)." ("「有効期限(年)」を入力してください。")|
|_no selected MONTH AND YEAR for expiration date_ | "Please enter "expiration date (year)." ("「有効期限(年)」を入力してください。")|
|_credit card name is incorrect / empty/ has special chars_ | "Card name incorrect Please enter the name written on the credit card in single-byte alphabets."("カード名義が正しくありません　クレジットカードに記載されている名前を半角英字で入力してください。") |


<br>

[Terms and Conditions](http://drive-html-viewer.pansy.at/?state=%7B%22ids%22:%5B%221-x9F1K8CogwB-CPVS-fZYD_nNkrr5gPU%22%5D,%22action%22:%22open%22,%22userId%22:%22108814499421595590720%22%7D) &nbsp;&nbsp;&nbsp; AND &nbsp;&nbsp;&nbsp;&nbsp;[Personal Information Protection Policy](http://drive-html-viewer.pansy.at/?state=%7B%22ids%22:%5B%221U-VbaGq0EmPzkN29tG5SDIupcDTd5JnE%22%5D,%22action%22:%22open%22,%22userId%22:%22108814499421595590720%22%7D) 

<br>

<a name="tooltip1">

:closed_lock_with_key: [Information is protected](#tooltip1/ "We are protecting personal information with SSL encryption technology. Your entry will be sent securely through the encryption process. ※ There is no concern that a third party can steal the information.") - hovering on this link opens the value of the [tooltip](https://www.google.com/search?q=tooltip+define&oq=tooltip+define&aqs=chrome.0.69i59j0l5.1983j0j4&sourceid=chrome&ie=UTF-8/ "tooltip definition" )

</a>

<br>

- [x] **I agree** - by ticking this, the user can continue on the next page and can avail of 7 days free trial. 

<br>

_<li>The screenshot below features information about inputting credit card information:</li>_

![Why enter credit card information](https://i.gyazo.com/c34554743527b175e3b533df1a9f6335.png)

<br>

Once all the stages are successfully completed, these welcome messages will soon follow.  

![notice to user](https://i.gyazo.com/6442772a591509e2c4e0b8494506cc3e.png )  
> **Controller Name:** `RegisterController/notice_to_user` 

<br>


![registration complete](https://i.gyazo.com/7bab5ece94a0378d8d1f88bb519e2e76.png)
> **Controller Name:** `RegisterController/complete` 


***
</a>

<a name="notice">

## Notices

To give users a brief idea of what to expect and how NC works, these notices will pop up on the screen. 

<img src="https://i.gyazo.com/d1b60311e7c9b52cd14bbb7c4b297bee.png" align=left width=450 />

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

<img src="https://i.gyazo.com/b719b3dc6ca7c3de64acb39dd2dbebd4.png" align=left width=450 />

<br>
<br>
<br>

:arrow_forward: _This is the introductory message for the first-time users. It also explains the process through a short comic strip, so users will gain insight on what **NC** is about_

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

Finally, users will be ask to answer few questions. This is when the [Questionnaire and Pop-Up Modals](https://github.com/kaira01/FORMAT/wiki/Questionnaire-and-Pop-up-Modals) come next. 

</a>

[Back to TOP](#back-to-top)

***
