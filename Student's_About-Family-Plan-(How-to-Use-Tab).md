```
//resume with if your family has an account 
//watch out for the links 
 // consider making a separate page to write down the routes and controller 

```

***
## Links 

1. [About Family Plan](#about-family)

    - [Registration is Here](#registration)

1. [If your family has an account](#with-account)

1. [If your family does not have an account](#without-account)

***
<a name="about-family">

## 1. About Family Plan 

Illustrations and steps of family plan are posted here that concern mostly on the payment methods, family management and flow of application with FAQ's 

> **Controller Name:** `PlanController/family` 

***

**Page Links** 

- [How to Apply for a Family Plan](https://gyazo.com/7f059857f0043f39a5655f6a3d491cc0)

- [Click here for free trial period and details](https://gyazo.com/a97f3658ebe8af353bc9faedbb02b53c.png)

- [How to keep using only family account with family plan](https://gyazo.com/194779665cfb69f8b58981144317d6e6.png)

![About Family Plan](https://gyazo.com/85b76b6bb0755c71a8410e6166cc2376.png)

</a>

***
<a name="registration">

**Registration is Here** 

Can enroll new and/ or current students to become a part of a family plan  

![Add Family Member](https://gyazo.com/537a731f0134d09ce953d59c30d4fa81.png)

> **Controller Name:** `/family/add` &nbsp; **Routes:** `/family/add` 

**Page Links**

- [Click here for how to cancel Apple ID payment subscription](https://gyazo.com/51bbf13119efbfdd3be3d0dcd27a7497.png)

- [Click here for how to cancel Google Play payment subscription](https://gyazo.com/9146c6b5eb027d6f1ce40498eea92120.png)

</a>

***

<a name="with-account">

### 2. If your family has an account

![existing account](https://gyazo.com/d75343d3ec209417ee2d0ce5a4dd4a1c.png)

route > /family/add_exist 

** 

Success 

![success result](https://gyazo.com/7053420b12dd6e0cee8ae3ab5cee86ed.png) 

route > /family/add_exist_confirm 

** 

continue 

https://gyazo.com/74b053db137007d129cd4cc46a210b9f.png & https://gyazo.com/5f31a802482b61b9d239d3dd16bb3564.png 

> Router::connect('/family/apply_plan', array('controller' => 'Family', 'action' => 'apply_plan'));

empty fields - Please fill out this field 

next 

https://gyazo.com/32cb769b382bfca6320b282b5582cbc0.png & https://gyazo.com/a266d1a372ad79a1bd9dd9b8f44b1f81.png 

> Router::connect('/family/apply_plan/confirm', array('controller' => 'Family', 'action' => 'apply_plan_confirm'));

COMPLETE 

https://gyazo.com/797f6bb513ab69583323a450a16a778b.png 

> Router::connect('/family/apply_plan/complete', array('controller' => 'Family', 'action' => 'apply_plan_complete'));
 
link :  Native Camp Member Support Center goes directly to CS inquiry page 

button : to family management page goes here https://gyazo.com/e061972ac55d27f4f2c23407758a13fc/png //this part will be emphasize more on the account/family management page 


---


fail 

- field conditions 

1. for empty fields - Email address and password do not match. 
Please check the input contents. (メールアドレスとパスワードが一致しません。入力内容をご確認ください。)

2. same email add w/ rep - It matches your email address. 
Please enter your family email address to be added. (ご本人様のメールアドレスと一致しています。
追加されるご家族のメールアドレスを入力してください。)

3. correct add wrong pass and vice versa - Email address and password do not match. 
Please check the input contents. (メールアドレスとパスワードが一致しません。入力内容をご確認ください。)

4. incorrect/ incomplete email - https://gyazo.com/242bf5b2cc5104f20a8c731d0fdcee6a.png 
(please enter a part following '<char>'. '<value>' is incomplete)

5. non-registered account - There is no registration with the email address you are looking for. 
Please check the input contents. (お探しのメールアドレスでご登録がございません。
入力内容をご確認ください。)

</a>

---

<a name="without-account">

### if your family does not have an account


</a>



