
## Corporate Representative Account Disabled 

Corporate representative account was manually DISABLED by Admin. Representatives would be unable to login and corporate members would also be affected. 

**Controller Name:** `CorporateRegistrationController/detail` &nbsp; **Routes:** `/corporate-registration/detail/*`

![status disabled](https://gyazo.com/477b921f377ec202741c357ad6f1e4ff.png)

***

|Possible Scenarios|Expected Result|
|:---:|:---:|
|_Status DISABLED while Corporate representative is still Login_|redirect to **`/corporation/login?status=disabled_account`** |
|_Representative tries to login_|render an error message: **`"There is an error in the login ID and password."`**|
|_Representative account was DISABLED_|Corporate members status would be `UNSUBSCRIBED OR FREE STATUS`.  |

 