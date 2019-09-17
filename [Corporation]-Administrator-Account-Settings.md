## Administrator Account Settings 

Representatives can view their profile details and can change their password. Any changes other than the password requires contacting the NativeCamp. 

**Controller Name:** `CorporationController/profile` &nbsp; **Routes:** `/corporation/profile`

![admin account setting](https://gyazo.com/c63e8894fce122e968469610b54380fc.png)

***

### Change Password 

Corporate representative can change their password. For incorrect, empty and invalid entry, the system returns form validation errors. After password change, representative redirects to **`/corporation/profile`**

**Controller Name:** `CorporationController/change_password` &nbsp; **Routes:** `/corporation/change-password`

![change password](https://gyazo.com/754c63295c972773dfd182d10bb70f88.png)

***

|Possible Scenarios|Expected Output|
|:---:|:---:|
|_lack characters_| "Enter a password between 8 and 16 characters." ("パスワードは8文字以上16文字以下で入力してください。") |
|_mismatch fields_| "Passwords do not match." ("パスワードが一致しません。")|
|_empty fields_|Error Message 1: "Please enter your password." ("パスワードを入力してください。") <br /> Error Message 2: "Password (for confirmation) is a required field. Please enter." ("パスワード（確認用）は必須項目です。入力してください。")|
|_incorrect current password_| "The current password is different." ("現在のパスワードがちがいます。")|

 