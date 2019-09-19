```
FOR NOW: 

> on ADMIN, Corporate `History of purchasing materials` is inaccessible 
> corporate users textbook history can be found on user manage `ORDER HISTORY` 
> how will corporate rep divide/ rather share the books>? 
> delivery information is stored in admin `TEXTBOOK ORDER HISTORY`
> check admin for more details

```

<a name="top">

## Purchase of Teaching Materials 

1. [Purchase of Teaching Materials Confirm](#confirm)
    * [Corporation Store Delivery Details](#store)
1. [Purchase of Teaching Materials Complete](#complete)

</a>

*** 

Displays all teaching materials in which representative can choose the type of teaching materials to purchase. 

**Controller Name:** `CorporationController/textbook_purchase` &nbsp; **Routes:** `/corporation/textbook-purchase`

![purchase](https://gyazo.com/65bbedb9f9412a3c03a295fce25c6ba2.png)
![purchase](https://gyazo.com/d550949ac16a3781fdabc04fab597984.png)
![purchase](https://gyazo.com/6289a4ec905e9664754c5797dada4c98.png)
![purchase](https://gyazo.com/eb309d6340069a54c936dd08cc5d49b2.png)
![purchase](https://gyazo.com/8fbb17543a0c1782c957b06bbc7acea0.png)
![purchase](https://gyazo.com/a05f8ca92b9a72f0127196c977cfb3bf.png)
![purchase](https://gyazo.com/4595aeaece5fc2eff8cb162cdcc64717.png)
![purchase](https://gyazo.com/dc3e0af135e4eb82a45fd5f7dba196ec.png)

*** 

<a name="confirm">

### 1. Purchase of Teaching Materials Confirm 

Order will not be settled unless the delivery address is SET. If there are no errors save the order and redirect representative to Purchase of Teaching Materials Complete page **`/corporation/purchase-complete`**

* Delivery address is **UNSET** for first time orders
* If there's previous shopping destination, delivery address is automatically SET but settings can still be change 

|Possible Scenarios|Expected Output|
|:---:|:---:|
|_error in purchase_|redirect to **`/corporation/textbook-purchase?error=item_error_`** |
|_missing parameters_|redirect to **`/corporation/textbook-purchase?error=missing_parameters`** |
|_form was submitted and transaction was a failure_|redirect to **`/corporation/textbook-purchase?error=`** |

***

**Controller Name:** `CorporationController/textbook_confirm` &nbsp; **Routes:** `/corporation/textbook-confirm` 

![purchase](https://gyazo.com/7b87d64df48bccf520b70a4937f8dea1.png)
![purchase](https://gyazo.com/2e090834b8a3d6a3dffb235266c1c131.png)

***

Orders will be save once the purchase is complete. 

|Possible Scenarios|Expected Output|
|:---:|:---:|
|_no session variables_|return error message: "missing_session_memcached_paramters"|
|_no shopping cart and destination_|return error message: "missing_cart_information"|
|_no new sales item was created_|return error message: "unable_to_create_new_sales"|
|_storing corporate receivable payment was unsuccessful_|redirect to **`unable_to_save_receivable_payment`** |

  
*** 

<a name="store">

> **Corporation Store Delivery Details**

Representative can update/ change the delivery address and other settings here. If there are no errors, redirect to **`/corporation/textbook_confirm?store_delivery_added=1`**.

**Controller Name:** `CorporationController/store_delivery` &nbsp; **Routes:** `/corporation/store-delivery`

![store delivery details](https://gyazo.com/2de56dbf46e63d1126e2ee0dd4b59f99.png)

</a>

*** 

<a name="complete">

### 2. Purchase of Teaching Materials Complete 

Completing the delivery details store the information on Admin Textbook Sales. For Corporate Delivery, there would be no Order ID. 

**Controller Name:** `CorporationController/purchase_complete` &nbsp; **Routes:** `/corporation/purchase-complete`

![purchase complete](https://gyazo.com/53ac888d582bfd3ad38e53bf1b17145a.png)

***

_Confirmation of Billing Details:_

After textbook purchase is completed, order details will reflect on Confirmation of Billing details page: _(Example)_

![confirm billing details](https://gyazo.com/2f6a1689176315401a58472e0623742c.png)

</a>

<br />

[Back to TOP](#top)