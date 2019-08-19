```
coin refill - campaign for 7-day free trial users. 
popular teacher campaign - campaign for users who attend a teacher's lesson for the first time 

```
*** 

## LINKS 

1. [Free Popular Teacher Campaign](#campaign)
1. [Coin Receiving Box](#coinbox)

*** 

## 1. Free Popular Teacher Campaign 

**Guidelines**

* 20-25 teachers will be displayed on user's page depending on the number of weeks in a month (25 instructors for 4 weeks; 20 instructors for 5 weeks). The total must equals to 100. 
* Admin (management) manually selects and add popular teachers. 




 
* register teacher > https://gyazo.com/ac317f6663bb8cdbc22d490ef8e000f7.png 
* campaign view > https://gyazo.com/a5f3f4b771e42620863375c14bb76ac1.png 

**Controller Name:**`PagesController/free_popular_teacher` &nbsp; **Routes:** `/campaign/free-popular_teacher`

* student chooses a teacher and reserved a slot on Sunday ONLY (based on campaign's timeslot)(//screenshot of timeslot here)
* lesson follows the same process with reserved lesson. after that, coin receiving box follows 

*** 

## 2. Coin Receiving Box 

This feature will be used as a basis for all future grants and bonuses. 

* If the lesson is a target for a **`Popular Teacher Free campaign Event`**, add return coin of campaign to user box table with user ID. 
* Members who have record in the receive box table can select receipts of coins from receipt box and get the coins. 

**Controller Name:** `PointsController/coin_box` &nbsp; **Routes:** `/coin/box/*`

WITHOUT CONTENTS

![coin receiving box](https://gyazo.com/1a5126646652fb04e3d97a4daf004c61.png)

*** 

WITH CONTENTS 

NOT RECEIVED > [not received](https://gyazo.com/617739be1b6f9e2e73b056a0427ed7c0.png)

RECEIVED/ RECEIPT HISTORY > [receipt history](https://gyazo.com/787b7656f2b7d26934809a808a397568.png)

```

> history > arranges contents in DESCENDING ORDER based on coinbox id 
> not received > arranges contents in DESCENDING ORDER based on coinbox id 
> with more receipt history > https://gyazo.com/56d5d09f4a3ba94d6bea912a0e587a4b.png

```