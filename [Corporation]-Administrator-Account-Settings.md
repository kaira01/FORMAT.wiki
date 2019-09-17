## Administrator Account Settings 

Representatives can view their profile details and can change their password. Any changes other than the password requires contacting the NativeCamp. 

**Controller Name:** `CorporationController/profile` &nbsp; **Routes:** `/corporation/profile`

![admin account setting](https://gyazo.com/c63e8894fce122e968469610b54380fc.png)

***

### Change Password 

Corporate representative can change their password. For incorrect, empty and invalid entry, the system returns form validation errors. After password change, representative redirects to **`/corporation/profile`**

**Controller Name:** `CorporationController/change_password` &nbsp; **Routes:** `/corporation/change-password`

![change password](https://gyazo.com/754c63295c972773dfd182d10bb70f88.png)

|||
|||
|||
|||
|||

* lack characters 
* mismatch fields 
* empty fields 
* incorrect current password 