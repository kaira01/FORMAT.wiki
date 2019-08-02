```
//still listing all possible conditions/ outputs 
//arranging
//resume in member information 

```
***

## LINKS 

1. [Family Management](#family)
2. [Member Information](#member) 
3. [Add Family](#addfamily)
    * [Add a new account](#add) 
    * [Add an existing account](#addexisting) 
4. [Details of Family Plan](#details) 
5. [Stop/ Deactivate the Family Plan](#stopplan)
6. [Activate/ Resume Family Plan](#activateplan)
  
*** 

## 1. Family Management 

For **`free users`** applying for a family plan, they will redirect to [usage/price](https://gyazo.com/a90b732966dd6e24a60fac350eaad233.png). **`Corporate users`**, on the other hand, will receive this [error message](https://gyazo.com/47602df94338a370234f2ed85274c43e.png). 

**Controller Name:** `FamilyController` &nbsp; **Routes:** `/family`

***

**1.1 Family Representative:**

```With Member/s``` 

![screenshot](https://gyazo.com/41d271eddf9bb63d6710a08f48f803ab.png) 

```Without Member/s```

![screenshot](https://gyazo.com/9f2d166ae8546460bd829201fc6b1e25.png) 

***

**1.2 Family Member:**

![screenshot](https://gyazo.com/d30aedc3a2d378374ea85fe26387f090.png)

***

## 2. Member Information 

Family representatives are the only ones allowed to edit/ update their members information. 

**Controller Name:** `FamilyController/member_edit` &nbsp; **Routes:** `/family/member/edit/:famPlanId/:userId`

![member information](https://gyazo.com/3c444962a04554db1656da652e9989dd.png)

*** 

```
1.1 Add Family

>  https://gyazo.com/ddb769de5038565ccd69a24232d5f815.png > add family member 

**Controller Name:** `FamilyController/add` &nbsp; **Routes:** `/family/add`

errors.

member email == parents email > Please match your email address. Please enter the email address of the family member to be added. ("")

for added errors refer to this (7 errors)> https://github.com/VJSOL/NativeCamp/blob/master/user/Controller/FamilyController.php#L204-L225 


1.2 Member Information 



> screenshot  

Conditions: 

. errors in name > Please enter the name of the representative in Japanese or alphabet. (代表者の名前を日本語またはアルファベットで入力してください)

. existing phone number > This phone number is already in use by another account. (この電話番号は既に他のアカウントによって使用されています)

** 

> family member edit complete 

**Controller name:** `FamilyController/member_edit_complete` &nbsp; **Routes:** `/family/member_edit_complete` https://gyazo.com/46ec92240a6d892430e56b524a9a7719.png 


*** 

1.3 Add a New Account 

members that are enrolled by the representative can directly signed in NC without having to go through the registration stage. 

conditions 

> empty fields (https://gyazo.com/3c6c06bf2b01353925968abb9f127d98.png) eng (https://gyazo.com/b0d2ff9605943803bf36e6936a76b78f.png)

> add is same with the rep > It matches your email address. Please enter your family email address to be added. ( ご本人様のメールアドレスと一致しています。追加されるご家族のメールアドレスを入力してください。)

> mismatch fields 
 
email > email has not been confirmed  メールが確認されていない

password > passwords do not match   パスワードが一致しません。

password lack >  Please enter a password confirmation between 8 and 16 characters. ( パスワード確認は8文字以上16文字以下で入力してください。)

** 

follows the same order as apply plan confirm 

same controller and routes and same conditions as well 

** 

follows the same order as apply plan complete 

same controller and routes and same conditions as well > https://gyazo.com/ba8966ae552469ec5e51e70dbecf0ef3.png


*** 

1.4 Add an Existing Account 

> enter the details of family member > https://gyazo.com/9b9b5b78be05ae31a46c3b498b47b963.png

> **Controller Name:** `FamilyController/add_exist` &nbsp; **Routes:** `/family/add_exist`

> Possible Conditions 

.mismatch fields > Email address and password do not match. Please check the input contents. 

.using unregistered email > There is no registration with the email address you are looking for. Please check the input contents.

** 

> add family member https://gyazo.com/3e339fc6ac64c109fd41f9843a0b3d4a.png 

> **Controller Name:** `FamilyController/add_exist_confirm` &nbsp; *Routes:* `/family/add_exist_confirm`
 
** 

> family plan application  (https://gyazo.com/820360e7574fb5d96194c9b13d742ff3.png)

> **Controller Name:** `FamilyController/apply_plan` &nbsp; Routes: `apply_plan`

> Conditions 

. use existing number - This phone number is already in use by another account (この電話番号は既に他のアカウントによって使用されています。')

. errors in rep real name- Please enter the representative's real name (代表者様の本名 (氏名) を入力してください。)

. errors in family real name - Please enter your family's real name (ご家族様の本名を入力してください。)

. special chars in rep name - The name of the representative has characters that can not be used. (代表者様の名前に使用できない文字が含まれています)

. special chars in family name - The family name has characters that can not be used. (ご家族様の名前に使用できない文字が含まれています。)

** 

> family plan application confirm (https://gyazo.com/672a38fc086552dff8c0150b7fd3d9a4.png)

> **Controller Name:** `FamilyController/apply_plan_confirm` &nbsp; **Routes:** `/family/apply_plan/confirm`

//create payment transaction > redirect here /family/apply_plan?noPaymentTransaction=1

//family plan error > flash message "A system error has occurred, please try again" then redirect to /family/apply_plan 

//unsuccessful payment > flash message "Payment did not succeed" then redirect to /family/apply_plan

** 

> family app plan complete (https://gyazo.com/1f4f3837c8dfbf7a27641e1dbc68e1de.png)

> **Controller Name:** `FamilyController/apply_plan_complete` &nbsp; **Routes:** `/family/apply_plan/complete`

*** 


## 2. Details of Family Plan 

redirect to the plan/trial page > check screenshot

*** 

## 3. Stop/ Deactivate Family Plan 

> deactivate plan ( https://gyazo.com/31f3d2bbaf1624239370ec282a51f12b.png )

> **Controller Name:** `FamilyController/member_deactivate_plan` &nbsp; **Routes:** `/family/member/deactivate_plan/:famPlanId/:userId`

Condition:

> check if on settlement process > will redirect here /user/account/deactivation/error

> system error > returns this error message "A system error has occurred, please try again" (システムエラーが発生致しました、再度お試しください) 

** 

> family plan deactivation complete  https://gyazo.com/1d1af874d4561c1798622ac2e905d06c.png 

> **Controller name:** `/family/member/deactivate_plan/complete` &nbsp; **Routes:** `member_deactivate_plan_complete`


** 

> family plan cancellation  https://gyazo.com/99ac1634d00d3e9808f763854b6a44b1.png 

>  Controller Name: `FamilyController/member_remove` &nbsp; Routes: `/family/member/remove/:famPlanId/:userId`

Conditions.

// redirect to family page if not family plan or not and old child 

 membership is paid > Cannot be removed from the family because you are using the family plan. Please suspend the family plan of the family in advance  

** 

> family plan deactivation complete https://gyazo.com/ac515b9c85e5a0ffcd59b679605fe4d5.png 

**Controller Name:** `FamilyController/member_remove_complete` &nbsp; **Routes:** `/family/member/remove/complete`

*** 

## 4. Activate/ Resume Family Plan  

> activate plan https://gyazo.com/6d250af97519c5b55b0c18b34e42045b.png

> **Controller Name:** `FamilyController/member_activate_plan` &nbsp; **Routes** `/family/member/activate_plan/:famPlanId/:userId`

condition. 

problem with the next charge date > redirect to member_activate_plan_error 

create payment transaction > /family?noPaymentTransaction=1

system error > A system error has occurred, please try again

**

> family member activate plan complete https://gyazo.com/817fe29fb3786985eeed50586ce63462.png 

> **Controller Name:** `FamilyController/member_activate_plan_complete` &nbsp; **Routes:** `/family/member/activate_plan/complete`
```




