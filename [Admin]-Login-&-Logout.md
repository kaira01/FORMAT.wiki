## Login 

Registered admins can log in using this page, formvalidation and flash message for any errors found on the form . 

```
1. site expires and the admin is automatically logged out. accessing a page would require re-entry of username and password. 
2. formvalidation > wrong login ID or password 
3. REMEMBER ME stores the users credentials which allow the admin user to immediately log in to the page without needing to input the password. 

```

![login page](https://gyazo.com/8afb125f9246c4b3fa116f6ed3890730.png)

*** 

## Logout 

admin logs out of the page. redirect to the login page /admin/login after logging out: 

Controller Name: `LoginController/logout`  &nbsp; Routes: `admin/logout`