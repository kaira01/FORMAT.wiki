
***
## LINKS 

<a name="account-top">

1. [Account Deactivation](#account-deactivation)

    - [Form Validation](#form)

    - [Error Messages](#error)

1. [Account Deactivation-Campaign](#deactivation-campaign)

1. [Membership Type after Deactivation](#deactivation-type)

</a>

***

<a name="account-deactivation">

## 1. Account Deactivation

Deactivating an account follows some steps. Here are the important things that users have to follow:
 
- First, users can visit the User Setting under the **"Configuration"** tab or;

- click their image found at the upper right side of the page, next to the word top

![procedure of withdrawal](https://i.gyazo.com/727c97e9cd41910da8612a3d88606807.png)

***

<a name="procedure-of-withdrawal">

<u>**A. Success**</u> 

</a>

![leave NC](https://i.gyazo.com/4aae3d76de3248f9e17bd8858391ebd2.png)

> **Controller Name:** `AccountDeactivationController/pre_confirm` &nbsp; **Routes:** `/account/deactivation/pre_confirm`

> **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#users) &nbsp; **Columns:** `id, email, notify_settlement_email, hash16, fail_flg, charge_flg, next_charge_date, created`

**Page Link**

- :email: <u><a href="https://i.gyazo.com/f448ef3cb6a0634b1d53a40baa37da05.png" target="_blank">Contact Us Here</a></u> 

*** 

![advance withdrawal](https://i.gyazo.com/9598a9e88fc2d2934c14fa9181d13b6f.png)

> **Controller Name:** `AccountDeactivationController` &nbsp; **Routes:** `/account/deactivation`

> **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-(N-to-Z)#users) | [users_deactivation_enquates](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-(N-to-Z)#users-deactivation-enquates)  &nbsp; **Columns:** `users.id, users.charge_flg, users.fail_flg, users.next_charge_date, users_deactivation_enquates.etc_text`

***

![complete withdrawal](https://i.gyazo.com/a61be130124fafa96a3503ace74739dd.png)

> **Controller Name:** `AccountDeactivationController/complete` &nbsp; **Routes:** `/account/deactivation/complete/*`

> **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-(N-to-Z)#users) | [users_deactivation_enquates](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-(N-to-Z)#users-deactivation-enquates) &nbsp; **Columns:** `users.id, users.card_company, users.fail_flg, users.charge_flg, users.hash16, users.email, users.memo, users.nickname, users.admin_flg, users.hash, users.next_charge_date, users.native_language2, users.deactivation_time, users.double_check_flg, users.card_company, users.monthly_payment, users_deactivation_enquates.user_id, users_deactivation_enquates.deactivation_time, users_deactivation_enquates.deactivation_type, users_deactivation_enquates.membership_type, users_deactivation_enquates.etc_text, users_deactivation_enquates.user_agent`

***

<u>**B. Fail**</u>

Should there are errors/ issues, this would be the display message: 

![account deactivation error](https://gyazo.com/356ed9a84ea0d31220125be83ddf6a8c.png)

> **Controller Name:** `AccountDeactivationController` &nbsp; **Routes:** `/account/deactivation/error`

***

<a name ="form">

**Form Validation**

1. **`link`** 

   1.1 Allow opening to new page/ tab: `NO`

   1.2 should redirect to the right screen/ URL

1. **`email notifications`** 

   2.1 users should receive a notification of completion of NC withdrawal procedure  
 
1. **`button`** 

   3.1 Default State: `Enabled`

   3.2 Clickable: `YES`

   3.3 should redirect to the right screen/ URL

1. **`textarea`**

   4.1 Required: `YES`

   4.2 State: `Editable`

   4.3 Maxlength: `3000` | Minlength: `1`

   4.4 Allow text-wrapping: `YES`

   4.5 Allow copy-paste of data: `YES`


</a>

***

<a name="error">

**Error Messages**

|Conditions|Error Messages|
|---|:---:|
|_free users want to withdraw_|"Free members can not withdraw" ("無料会員の方は退会ができません。")|
|_empty reason of withdrawal field_|"Please indicate the reason for withdrawal." ("退会の理由を記載してください。")|

</a>

</a>


***

<a name="deactivation-campaign">

## 2. Account Deactivation - Campaign

Before a complete account withdrawal, users can still decide whether to enroll in an ongoing campaign or proceed to the withdrawal procedure. Clicking the **"Join a campaign"** button will complete the campaign's operation. 

![notice before withdrawal](https://i.gyazo.com/bb0f9ef2f19b4bb449e9f7818d7b54c9.png)

> **Controller Name:** `AccountDeactivationController/trial_campaign` &nbsp; **Routes:** `/account/deactivation/trial_campaign`

> **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-(N-to-Z)#users) | [continuation_campaign](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-(A-to-M)#continue-campaign) &nbsp; **Columns:** `users.id, users.status, users.parent_id, users.card_company, users.next_charge_date, users.charge_flg, users.fail_flg, users.hash16, users.created, continuation_campaign.user_id, continuation_campaign.status`

***

<img src="https://i.gyazo.com/8caefa0bad78a8591f57521ad6a6fefc.png" alt="campaign complete" width= 612, height=400 />

> **Controller Name:** `AccountDeactivationController/campaign_complete` &nbsp; **Routes:** `/account/deactivation/campaign_complete`

</a>


***


<a name="deactivation-type">

##  3. Membership Type after Deactivation

<br />

The following table shows the status of the users after they deactivated their accounts. Depending on the membership type, users can either withdraw or won't be able to. 

| Administrator's flag status | Membership Type | Remarks  |
|----------|:-------------:|:-------------:|
|  ON | FREE  | User can still withdraw  | 
| OFF | WITHDRAWN  | User can't withdraw |

</a>
 
[Back to TOP](#account-top)

***
