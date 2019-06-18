
***
## LINKS 

<a name="account-top">

[1. Steps on Withdrawing Account](#account-deactivation)

[2. Account Deactivation-Campaign](#deactivation-campaign)

[3. Membership Type after Deactivation](#deactivation-type)

</a>

***

<a name="account-deactivation">

# ACCOUNT DEACTIVATION/ WITHDRAWAL 

<br />

## Steps on Withdrawing Account 

Deactivating an account follows some steps. Here are the important things that users have to follow:
 
<br />

**A.** REMINDERS: There are 2 ways to land on the deactivation page.: 

&nbsp;&nbsp;&nbsp; _1. First, users can visit the User Setting under the **"Configuration"** tab or;_

&nbsp;&nbsp;&nbsp; _2. click their image found at the upper right side, sitting next to the word top_

<br />

**B.** Either way, they will be directed to the account settings.

<br />

**C.** At the bottom page, they will found this. 

![procedure of withdrawal](https://i.gyazo.com/727c97e9cd41910da8612a3d88606807.png)

<br>

<a name="procedure-of-withdrawal">

**D.** Clicking the <u>[Procedure of withdrawal is this >](#leave-nc)</u> link  will direct them to the next page. Following that, users will have to choose between leaving **NC** or an "**Advance Withdrawal Procedure**" instead.

</a>

<a name="leave-nc">

![leave NC](https://i.gyazo.com/4aae3d76de3248f9e17bd8858391ebd2.png)
> **Controller Name:** `AccountDeactivationController/pre_confirm`

> **Routes:** `/account/deactivation/pre_confirm`

</a>

<br />

:email: <u><a href="https://i.gyazo.com/f448ef3cb6a0634b1d53a40baa37da05.png" target="_blank">Contact Us Here</a></u>

<br />



&nbsp;&nbsp;&nbsp; _1. Choosing the **"Consider a little more"** button returns the user to_ [/mypage](https://i.gyazo.com/e33d7c4d260df09e5d1c56eae72d3c2d.png). 

&nbsp;&nbsp;&nbsp; _2. Choosing the "**Advance Withdrawal Procedure**" button pops up this message instead._

![advance withdrawal](https://i.gyazo.com/9598a9e88fc2d2934c14fa9181d13b6f.png)
> **Controller Name:** `AccountDeactivationController`

> **Routes:** `/account/deactivation`

> **Table Name:** [users_deactivation_enquates](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables#users-deactivation-enquates) 

> | Column |
> |:---------:|
> | etc_text|


<br />

**E.** Lastly, choosing to withdraw will display this message: 

![complete withdrawal](https://i.gyazo.com/a61be130124fafa96a3503ace74739dd.png)
> **Controller Name:** `AccountDeactivationController/complete`

> **Routes:** `/account/deactivation/complete/*`

</a>


***

<br />

<a name="deactivation-campaign">

## Account Deactivation - Campaign

Before a complete account withdrawal, users can still decide whether to enroll in an ongoing campaign or proceed to the withdrawal procedure. Clicking the **"Join a campaign"** button will complete the campaign's operation. 

![notice before withdrawal](https://i.gyazo.com/bb0f9ef2f19b4bb449e9f7818d7b54c9.png)

> **Controller Name:** `AccountDeactivationController/trial_campaign`

> **Routes:** `/account/deactivation/trial_campaign`

<br />

<img src="https://i.gyazo.com/8caefa0bad78a8591f57521ad6a6fefc.png" alt="campaign complete" width= 612, height=400 />

> **Controller Name:** `AccountDeactivationController/campaign_complete`

> **Routes:** `/account/deactivation/campaign_complete`

</a>


***
<br />

<a name="deactivation-type">

##  Membership Type after Deactivation

<br />

The following table shows the status of the users after they deactivated their accounts. Depending on the membership type, users can either withdraw or won't be able to. 

| Administrator's flag status | Membership Type | Remarks  |
|----------|:-------------:|:-------------:|
|  ON | FREE  | User can still withdraw  | 
| OFF | WITHDRAWN  | User can't withdraw |

</a>
 
[Back to TOP](#account-top)

***
