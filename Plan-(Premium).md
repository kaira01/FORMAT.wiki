***

//bug is found  
//redirect to wrong link 

## LINKS 

[Premium Plan](#premium)
[Success](#success) 
[Fail](#fail)

```
corporate members trying to enroll on a premium plan > https://gyazo.com/5df285f31b8b389eb126526ebb173605.png 
family members trying to enroll on a premium plan > https://gyazo.com/a3d8c227445748081afab8f2f3259b36.png 

translation : You cannot change the plan because you are participating in the Family Plan. To change the plan, the representative of the family must cancel the family plan of the family who wants to change the plan.


```

***

## 1. Premium Plan

**Possible Scenarios:**

|Conditions|Expected Results|
|:---:|:---:|
|_unsupported premium payment plan_|redirect to top page if premium payment plan not supported|
|_users who are already subscribed with the plan_|returns flash message: **`"You have already subscribed to the premium plan"`**|
|_app plan user_|return this message: **"Premium plan has already been subscribed. When transferring from app payment (Apple ID payment, Google Play payment) to credit payment, application payment cancellation procedure and credit payment plan"**|

**Controller Name:** `PlanController/premium`

![plan premium](https://gyazo.com/ef0b5f0919c434398ff275d08959bfff.png)



*** 

**Payment Credit Charge**

![payment credit charge](https://gyazo.com/1c238e33ecc7dc24e0c708a8511ae5ae.png) 

> payment_credit_charge

*** 

**Payment Credit Charge Confirm** 

![payment credit charge confirm](https://gyazo.com/578256de52261b7ae2847dec1df4a55f.png)


*** 

**Payment Credit Charge Complete**

![payment credit charge complete](https://gyazo.com/4297d249aa8bb9185d616a8532236696.png)


```

//failed settlement 

* user inputs failed settlement card 
> credit charge 
> credit charge confirm 
> returns to credit charge  ? 


```

```
//createpaymenttransaction

credit retry > https://gyazo.com/62c8ea1705c2434f3ac6da2d83ddbfa7.png 


```

