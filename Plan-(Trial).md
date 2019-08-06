*** 

## LINKS 

1. [7-day free Trial](#freetrial)

//success
1. [Registration](#registration)
   * [Registered Credit Card](#registered)
   * [New Credit Card](#newcard)

//fail 

*** 

<a name="freetrial">

## 1. 7-day Free Trial 

For Paid, Trial, Fail or Force Settlement members, they will get this flash message **`"A free trial can only be used once per person. (無料トライアルはお1人様1回のみのご利用となります。)"`**.

**Controller Name:** `PlanController/trial`

![plan trial](https://gyazo.com/79cadd8edc76232bd8ef8ba7b2354786.png) 

</a>

*** 

<a name="">

## 2. Registration 

<a name="registered">

### 2.1 Registered Credit Card

**Controller Name:** `PaymentController/payment_credit_register`

![next step](https://gyazo.com/7110e9c8cd52ba711f834cb63697f236.png)

*** 

**Payment Credit Register Confirm**

Controller Name: `PaymentController/payment_credit_register_confirm`

![credit register confirm](https://gyazo.com/f323833464238a6b187ee70db7bc771c.png)

*** 

**Payment Credit Register Complete**

**Controller Name:** `PaymentController/payment_credit_register_complete`

![completion of free trial registration](https://gyazo.com/6783d64a123aa5b271327a55e2e791d5.png) 

</a>

***
<a name="newcard"> 

### 2.2 New Credit Card

Empty and incorrect entry returns error messages that will ask the users to enter the valid information on the fields. 

![new credit card](https://gyazo.com/e6a2b3d2bbaae53a890f5247ae90d58e.png)

*** 

**Payment Credit Change**

Controller Name: PaymentController/payment_credit_change

![payment credit change](https://gyazo.com/e7ac8c22c8188a1488cba40a1e61d58e.png)

*** 

**Payment Credit Change Complete**

Controller Name: `PaymentController/payment_credit_change_complete`

![payment credit change complete](https://gyazo.com/d518701a39490c7d6f14f5fd4598b180.png) 

```
*** 
</a>

</a>

