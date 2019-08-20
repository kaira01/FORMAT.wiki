*** 

## LINKS 

1. [Coin Refill Campaign](#coinrefill)
1. [Coin Receiving Box](#coinbox)
    * [Coin Page](#coinpage)

*** 

<a name="coinrefill">

## 1. Coin Refill Campaign 

Allow members to refill bonus coins during free trial period.  

_Guidelines:_

* Limitation Count: 1 person once a day only
* Refill is found in Coin Receiving Box
* Refill is possible even with unfinished transactions 
* Refill Targets are members who have 0 coins and those who have insufficient coins during the time of reservation 

***

**Campaign Overview**
* **`Coin Refill`** Activation button will be activated during free trial period and if the user has 0 coins. Other than that, the button will be disabled. 

**Controller Name:** `PagesController/trialWeek` &nbsp; **Route:** `/campaign/trial_week`

![campaign banner 1](https://gyazo.com/2d72333e3d12252975fd650d0307754c.png)
![campaign banner 2](https://gyazo.com/1bf58618f59cf42584a11d92701748c3.png)

</a>

*** 

**Coin**

Students who are under the free trial period will expect to 

![on coin side](https://gyazo.com/d0efb6c845747ad10eec5b5559da5d00.png)

***

<a name="coinbox"> 

## 2. Coin Receiving Box 

**Controller Name:** `PointsController/coin_box` &nbsp; **Routes:** `/coin/box/*`

_Empty Coin Box:_

Those who have not yet participated on the campaign will expect to see this display form.

![coin receiving box](https://gyazo.com/1a5126646652fb04e3d97a4daf004c61.png)

*** 

_With Contents:_ 

> Inbox/ Not Received: 

Clicking the button displays this [`dialog box`](https://gyazo.com/fbf7db6d88b3040a1f9984449c32ae17.png). After that, the coin amount will be added on the user's current coins. 

![not received](https://gyazo.com/617739be1b6f9e2e73b056a0427ed7c0.png)

***

> Receipt History:

Receipt history shows all the received coins, displayed separately with the amount and the date it was received. 

![receipt history](https://gyazo.com/ae87c5c5aedcb67ca4b4d96ca62cce56.png)


</a>


