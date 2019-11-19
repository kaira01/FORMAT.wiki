## Purchase Textbook 

1. [Paperback](#paperback)
1. [Ebook](#ebook)
1. [Versant](#versant)

*** 

<a name="paperback">

### 1. PAPERBACK

Also known as the store page, students can purchase teaching materials in this page. Should display all the textbooks which users can choose from. 

* If the user has a corporate id, redirect to error page `/error_corporate_account`
* Family members with **Do not allow Purchases** setting cannot buy textbooks

***

**Controller Name:** `StoreController/mobapp_store` 

![mobapp store paperback ](https://gyazo.com/ebeb116c18d0f7be7778dfaa16cae4dc.png)

*** 

### Store Confirm (Paperback) 

Users are proceed here to check their purchases and if successful render store complete `/mobapp/store/complete?transaction_complete=1&token=` page. Enable **To Settle** button only if the student already has an address. Delivery address can still be set or unset. 

* Error in the token redirects user to `/mobapp/store`
* Error in process product items redirect user to `/mobapp/store?error=item_error_`
* Return missing parameters, `/mobapp/store?error=missing_parameters&token=`
* Shipping process error redirects to `/mobapp/store?error=`
* Errors before completing the process redirects user to `/mobapp/store/failure?error=` 

*** 

**Controller Name:** `StoreController/mobapp_store_confirm` 

![store confirm](https://gyazo.com/51f701bfe24211d10d9439395213076b.png)

*** 

**SET DELIVERY ADDRESS**

Users can change the delivery address settings, especially if the fields are empty. 

* Redirect to confirm page if there are no errors in saving the delivery address `/mobapp/store/confirm?store_delivery_added=1&token=`
* If previous shipping information is already available, set information. Users can also update the value of the fields.  

*** 

**Controller Name:** `StoreController/mobapp_store_delivery` 

![set delivery address](https://gyazo.com/6246d05e376c19b6661d02654e43b02e.png)

</a>

*** 

<a name="ebook">

### 2. EBOOK 

Users can purchase ebook materials which will allow them to read and access purchased books via their electronic devices. Redirect to `/error_corporate_account` page if the user is a corporate account 

**Controller Name:** `StoreController/StoreController`

![ebook store purchase page](https://gyazo.com/6143533340ccf974c9b1897d980004d4.png)

*** 

### Store Confirm (E-book)

Users can review the ebook purchases before completed. 

* Return missing parameters `<url>/?error=missing_parameters&token`
* Redirect to Callan registration page `/mobapp/callan/register?token=` if the user is not yet Callan registered [screenshot](https://gyazo.com/35e75f0136162c70eb2da0cb57d27dda.png)
* Errors in processed items redirect user to `<url>/?error=item_error_`
* If the condition is success, redirect to complete page `/mobapp/store_ebook/complete?transaction_complete=1&token=`. If there are errors, redirect to `/mobapp/store/failure?error=`

*** 

**Controller Name:** `StoreController/mobapp_ebook_confirm` 

![store confirm](https://gyazo.com/31f2fac5d08d067d5a7509cae4b8625d.png)

</a>

*** 

<a name="versant">

### 3. VERSANT 



</a>