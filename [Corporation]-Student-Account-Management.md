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

Corporate representative creates an account for a single corporate user. User can automatically login to the NativeCamp page without registering to the 7-day free trial. _(Note: Corporate Premium Users are automatically given with 3000 or 3100 monthly bonus coins after registration.)_

**Controller Name:** `CorporationController/create_account` &nbsp; **Routes:** `/corporation/create-account`

![add student acct](https://gyazo.com/67670ebb1b5afadc45f47da88a0d9b01.png) <br />

*** 

### B. Create Accounts in Bulk 

Representatives can start a bulk registration. One time registration for multiple accounts. 

**Controller Name:** `CorporationController/import_account` &nbsp; **Routes:** `/corporation/import-account`

![batch creation](https://gyazo.com/26abcbe9d09e4252638e04ee208932c2.png)
![batch creation](https://gyazo.com/a2f991d6fbacf1a8070f436756699045.png)

*** 

**Import Account**

Representatives can follow the [`sample format`](https://gyazo.com/bdc0d6dfc803d90b249d61828e5f3896.png) before uploading batch accounts. 

**Controller Name:** `CorporationController/import_result` &nbsp; **Routes:** `/corporation/import-result`

***

_Success Scenario:_

No errors are found on the files. Proceeding to the next step will reflect details on Student Account Management Page **`/corporation/account-management`**

![success scenario](https://gyazo.com/5e4e47037cbecd85fbd3d444d50af2b1.png)
![success scenario](https://gyazo.com/aa81f62f23e397a4d5034af38c8db93e.png)
  
*** 

_Fail Scenario:_

There are some errors found on files. Representative can download the file and modify the contents. Proceeding to the next step is not possible. 

|Possible Scenarios|Expected Output|
|:---:|:---:|
|_count of accounts exceeded 200_| return error message: "The number of accounts that can be registered at once has been exceeded. Please upload a file within 201 lines."|
|_duplicate email address_|return error message: "Duplicate email address"|
|_invalid file extension_|return error message: "The file format is invalid. Follow the template file format."|

<br />

![fail scenario](https://gyazo.com/5c38da9a317dad0507d13289fbcf51ad.png)
![fail scenario](https://gyazo.com/9362f12f9830281a6920ecd73ed0cc46.png)


</a>

*** 

<a name="addcoin">

## 2. Add Coin 

Coin distribution is **ONLY** possible for Corporate Standard Users. Corporate Premium Users are awarded with monthly bonus coins after registration. 

|Possible Scenarios|Expected Output|
|:---:|:---:|
|_number of coins is not enough_|return error message: "There are not enough coins"|
|_number of coins is not in hundreds_|return error message: "Enter the number of coins to be distributed (100 coin units)"|

<img src="https://gyazo.com/408b23a617d14eac864e81b414471b7c.png" alt="addcoin" width= 1000 /> 

</a>


***

<a name="search">

## 3. Search 

If there are data that match to the entered fields, display them including the count else return nothing. 

_Example:_

![search field](https://gyazo.com/7eb18f915685ac2e440f22b570326f65.png)


</a>

*** 

<a name="stop">

## 4. Stop and Resume Plans 

**Stop Plan**

Representative can stop and resume the plans anytime. Stopping the plan comes in three (3) types:

* **Stop Now** - plan stops immediately and corporate user won't be able to login. User Membership Type on Admin would be `BANNED` 
* **Will Stop before the Next Charge Date** - plan stops before the scheduled next charge date 
* **Stop by Specifying Date and Time** -  plan can be stop within one (1) year range. 

<img src="https://gyazo.com/8b75eedbcbd3c9bad73f174a40b59dbd.png" alt="stopplan" width= 1000 /><br />

_Student Account Page:_

![on student account page](https://gyazo.com/fc10e96db0a1e4c11d921c236821a974.png)

*** 

**Resume Plan** 

In resuming plans, representative will have to choose the corporate type again. 

* On [ADMIN], once the plan resumes student membership type will change from `BANNED` to `Corporate Premium Plan` or `Corporate Standard Plan`.
* Coins will be redistributed for Corporate Premium Members 

<img src="https://gyazo.com/0152cf818a1cf011db529de830c120cd.png" alt="resume" width= 1000 />

</a>

<br />

[Back to TOP](#top)