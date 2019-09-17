## Coin Purchase 

Allow representative to purchase and check the availability of coins. 

**Overview:**
1. Acceptable values are hundreds only (example: 100, 200, 300 etc.)
2. Purchased coins can **ONLY** be distributed to Corporate Standard Users. Corporate Premium users have fixed **`MONTHLY BONUS COINS`** amounting to  3000 or 3100 coins depending on the number of days in a month. _(100 coins each day)_

***

**Controller Name:** `CorporationController/coin_purchase` &nbsp; **Routes:** `/corporation/coin-purchase`

![coin purchase](https://gyazo.com/030ad2a7c0fec5c3a09c314683ac3307.png)

*** 

### Coin Purchase Confirm 

Once a valid value is entered, the system returns a result along with the monetary value of the coin in Yen. The purchase amount would be twice the number of coins. _(ex: coins = 100 / purchase amount = 200)_

* For successful purchase, this [`display modal`](https://gyazo.com/df3305295a69d6cf165f99c3e0e0c293.png) appears and corporate representative redirects to Coin Purchase Page 
* **_Note:_** "The coin purchase price will be charged on the next billing date together with the monthly fee. Coin purchase price will be charged immediately (purchase date)."

**Controller Name:** `CorporationController/coin_confirm` &nbsp; **Routes:** `/corporation/coin-confirm`

![coin confirm](https://gyazo.com/b4288878c0b05b2151fbee9d82696646.png)
