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

_These modals appear after entering fields:_ 

![display modal 1](https://gyazo.com/0d9c6fd16c342519bcf53fd96063053f.png)



![display modal 2](https://gyazo.com/5bf63c837d24cc865b8c9c0b475efa1e.png) 



> closing the 2nd display modal redirects the rep to the student account management 

1. corporate premium users would automatically be awarded with 3k coins while corporate standard users receive 0 coins. 
2. add a screenshot to prove your point
3. corporate representative is the sole payer for all corporate accounts. next charge date would be one month after the corp rep enrolls ; regardless of the registration date of the corporate users, next charge date remains the same for everyone   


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