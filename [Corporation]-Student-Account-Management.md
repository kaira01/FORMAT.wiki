## Student Account Management  

1. [Add Account](#account)
1. [Add Coin](#addcoin)
1. [Search](#search)
1. [Stop and Resume Plans](#stop)

*** 

Displays a list of all registered corporate users:  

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

Corporate representative creates an account for a corporate user. User can automatically login to the NativeCamp page without registering to the 7-day free trial. _(Note: Corporate Premium Users are automatically given with 3000 or 3100 monthly bonus coins after registration.)_

**Controller Name:** `CorporationController/create_account` &nbsp; **Routes:** `/corporation/create-account`

![add student acct](https://gyazo.com/67670ebb1b5afadc45f47da88a0d9b01.png) <br />

*** 

**Additional Guidelines:** 

![additional guidelines](https://gyazo.com/c72a96743e227f52a8b4c063dbd7e5e0.png)

*** 

### B. Create Accounts in Bulk 

Representatives can start a bulk registration. Multiple accounts can be created at a single time. 

**Controller Name:** `CorporationController/import_account` &nbsp; **Routes:** `/corporation/import-account`

![batch creation](https://gyazo.com/26abcbe9d09e4252638e04ee208932c2.png)
![batch creation](https://gyazo.com/a2f991d6fbacf1a8070f436756699045.png)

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