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

Additional Guidelines > https://gyazo.com/c72a96743e227f52a8b4c063dbd7e5e0 

Closing the modals will redirect the representative on Student Account Management. Registered account will reflect on the table: 

* 3000 monthly bonus coins are awarded to Corporate Premium Users 




_Example:_

![example](https://gyazo.com/3f36c12d749674cc2f6dfb08b6154878.png)

```

1. corporate premium users would automatically be awarded with 3k coins per month as monthly bonus while corporate standard users receive 0 coins from the date o  registration. > check memo on admin user manage 
2. add a screenshot to prove your point
3. corporate representative is the sole payer for all corporate accounts. next charge date would be one month after the corp rep enrolls ; regardless of the registration date of the corporate users, next charge date remains the same for everyone   
4. payment amt = number of accounts x plan monthly fee + booking option fee 


***

### B. Create Accounts in Bulk 

</a>


*** 

<a name="addcoin">

## 2. Add Coin 

add coin is exclusive for corporate standard users ONLY. 

</a>


***

<a name="search">

## 3. Search 

</a>

*** 

<a name="stop">


## 4. Stop and Resume Plans 