
***
## LINKS 

<a name="account-top">

1. [Steps on Withdrawing Account](#account-deactivation)

   - [Form Validation](#form)

1. [Account Deactivation-Campaign](#deactivation-campaign)

1. [Membership Type after Deactivation](#deactivation-type)

</a>

***

<a name="account-deactivation">

## 1. Steps on Withdrawing Account 

Deactivating an account follows some steps. Here are the important things that users have to follow:
 
a. There are two ways for users to access the account deactivation page: 

- First, users can visit the User Setting under the **"Configuration"** tab or;

- click their image found at the upper right side of the page, next to the word top

![procedure of withdrawal](https://i.gyazo.com/727c97e9cd41910da8612a3d88606807.png)

<a name="procedure-of-withdrawal">

### Success 

b. Clicking the **Procedure of withdrawal is this >** link  will direct them to the next page. Following that, users will have to choose between leaving **NC** or an "**Advance Withdrawal Procedure**" instead. 

</a>

![leave NC](https://i.gyazo.com/4aae3d76de3248f9e17bd8858391ebd2.png)

> **Controller Name:** `AccountDeactivationController/pre_confirm` &nbsp; **Routes:** `/account/deactivation/pre_confirm`

> **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#users) &nbsp; **Columns:** `id, email, notify_settlement_email, hash16, fail_flg, charge_flg, next_charge_date, created`

**Page Link**

( :email: <u><a href="https://i.gyazo.com/f448ef3cb6a0634b1d53a40baa37da05.png" target="_blank">Contact Us Here</a></u> )

c. Choosing the **"Consider a little more"** button returns the user to_ [/mypage](https://i.gyazo.com/e33d7c4d260df09e5d1c56eae72d3c2d.png). Selecting the "**Advance Withdrawal Procedure**" button pops up this message instead.

![advance withdrawal](https://i.gyazo.com/9598a9e88fc2d2934c14fa9181d13b6f.png)

> **Controller Name:** `AccountDeactivationController` &nbsp; **Routes:** `/account/deactivation`

> **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#users) &nbsp; **Columns:** `id, charge_flg, fail_flg, next_charge_date`

> **Table Name:** [users_deactivation_enquates](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#users-deactivation-enquates) &nbsp; **Column:** `etc_text`

d. Lastly, choosing to withdraw will display this message: 

![complete withdrawal](https://i.gyazo.com/a61be130124fafa96a3503ace74739dd.png)

> **Controller Name:** `AccountDeactivationController/complete` &nbsp; **Routes:** `/account/deactivation/complete/*`

> **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#users) &nbsp; **Columns:** `id, card_company, fail_flg,charge_flg, hash16, email, memo, nickname, admin_flg, hash, next_charge_date, native_language2, deactivation_time, double_check_flg, card_company, monthly_payment`

> **Table Name:** [users_deactivation_enquates](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#users-deactivation-enquates) &nbsp; **Columns:** `user_id, deactivation_time, deactivation_type, membership_type, 
etc_text, user_agent`

***

**Fail**

Should there are errors/ issues, this would be the display message: 

![account deactivation error](https://gyazo.com/356ed9a84ea0d31220125be83ddf6a8c.png)

> **Controller Name:** `AccountDeactivationController` &nbsp; **Routes:** `/account/deactivation/error`

</a>


***

<a name="deactivation-campaign">

## 2. Account Deactivation - Campaign

Before a complete account withdrawal, users can still decide whether to enroll in an ongoing campaign or proceed to the withdrawal procedure. Clicking the **"Join a campaign"** button will complete the campaign's operation. 

![notice before withdrawal](https://i.gyazo.com/bb0f9ef2f19b4bb449e9f7818d7b54c9.png)

> **Controller Name:** `AccountDeactivationController/trial_campaign` &nbsp; **Routes:** `/account/deactivation/trial_campaign`

> **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#users) &nbsp; **Columns:** `id, status, parent_id, card_company, next_charge_date, charge_flg, fail_flg, hash16, created `

> **Table Name:** [continuation_campaign](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#continue-campaign) &nbsp; **Columns:** `user_id, status`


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
