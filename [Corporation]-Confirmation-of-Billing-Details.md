## Confirmation of Billing Details 

Displays the billing detail of the representative (tax-inclusive). Currently the tax value is 8%, so the total amount is 6426. with the new tax (10%) 6450 

```
#to be arrange 

there are 3 ways that corporate representative spend money: 
1: Corporate member usage fee 
2: Textbook purchase price
3: Coin purchase price (coin x 2 = amount in yen)

affected pages:
1. create account 
2. balance inquiry
3. payment receivable 

```

Controller Name: `` &nbsp; Routes: `/corporation/balance-inquiry`

![confirmation of billing details](https://gyazo.com/218380fa5d23273db2fc232087b1d5c0.png)

```
#to be arrange 

1. next charge date would always be the first day of the month //on oct 1 (wherein billing month would be next month nov 1), amount rate increased by 10% (tax)

2. 8% for those before November 
10% only for those after November (from 6426 to 6545) 

3. guideline on billing > https://gyazo.com/11773b747cf638cb772849c652de41b7 route: /corporate/price 

4. include a sample billing computation > check backlog NC-6337 

5. page limit is 20 and details are arranged in descending order by purchase date 

6. CURRENTLY (9-17-2019), there is a promo for the corporate premium users in which the rate is reduced from 7500 to 5950 

7. since corporate plans are postpaid, their october billing date would reflect on nov 1. 