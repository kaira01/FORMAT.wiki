## Student Account Management  

1. [Add Account](#account)
1. [Add Coin](#addcoin)
1. [Search](#search)
1. [Stop and Resume Plans](#stop)

*** 

Displays a list of all registered corporate users, including their membership type:  

* Arranged in Descending Order based on Member's ID
* Page Limit is 20  

**Controller Name:** `CorporationController/account_management` &nbsp; **Routes:** `/corporation/account-management`

![Student account management](https://gyazo.com/a044974c5e00ab9b2e567da429725649.png)

*** 

<a name="account">

## 1. Add Account 

There are two(2) ways to add corporate users: 
 
* Add Student Account
* Create Accounts in Bulk 

***

### A. Add Student Account

Corporate representative creates an account for a corporate user. User won't have to undergo the signup process and can login on student page using the registered mail address and password.

**Controller Name:** `CorporationController/create_account` &nbsp; **Routes:** `/corporation/create-account`

![add student acct](https://gyazo.com/67670ebb1b5afadc45f47da88a0d9b01.png)

*** 

These modals will appear after representative create account: 

![display modal 1](https://gyazo.com/0d9c6fd16c342519bcf53fd96063053f.png)



After closing the modals, representative will redirect on Student Account Management. Registered account will reflect on the table

_Example:_

![example](https://gyazo.com/3f36c12d749674cc2f6dfb08b6154878.png)

```

_These modals appear after entering fields:_ 



![display modal 2](https://gyazo.com/5bf63c837d24cc865b8c9c0b475efa1e.png) 



> closing the 2nd display modal redirects the rep to the student account management 

1. corporate premium users would automatically be awarded with 3k coins per month as monthly bonus while corporate standard users receive 0 coins from the date o  registration. > check memo on admin user manage 
2. add a screenshot to prove your point
3. corporate representative is the sole payer for all corporate accounts. next charge date would be one month after the corp rep enrolls ; regardless of the registration date of the corporate users, next charge date remains the same for everyone   
4. payment amt = number of accounts x plan monthly fee + booking option fee 


***

### B. Create Accounts in Bulk 

</a>


*** 

<a name="search">

## 2. Search 

</a>

*** 

<a name="stop">


## 3. Stop and Resume Plans 