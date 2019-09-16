
## Special Login 

If there is company data and no validation errors exist, representative will redirect on **`Account Management`** page. 

**Controller Name:** `CorporationController/sl` &nbsp; **Routes:** `/corporation/login/sl` 

![special login screenshot](https://gyazo.com/d6c73e25962b177564cd138c65215e1e.png)

***

```

#explain further

|Possible Scenarios|Expected Output|
|:---:|:---:|
|_data is not company_|redirect to **`/corporation/login`**|
|!admin| return error message: **`"Login ID or password is incorrect"`** |
|no corporate data|return error message: **`"Corporate email does not exist or disabled"`** |
 
```
by jengo >  this is special login page where representatives can contest their concerns/ queries . #should i separate it? 

```
  
