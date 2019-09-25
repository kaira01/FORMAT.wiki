## Login 

Registered ADMINS can log in using this page. Entering the page requires registered login ID & password:

|Scenarios| Expected Output|
|:---:|:---:|
|_admin is logged out and want to access page or site expires_|return message: "You must be logged in to view this page."|
|_error in one or both fields_|return message: "Login ID or password is incorrect" |
|_status is not ACTIVATED_|return message: "Your account is not yet activated" |   
|_'Remember Me' checkbox is ticked_|save admin credentials which allow quick login|

*** 

![login page](https://gyazo.com/8afb125f9246c4b3fa116f6ed3890730.png)

*** 

## Logout 

Admin decides to log out of the page. Redirect to login page `/admin/login` after successfully logging out: 

Controller Name: `LoginController/logout`  &nbsp; Routes: `admin/logout`

//gif here