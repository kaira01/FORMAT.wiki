<a name="top">

## FROM TEACHER 

### Message

Displays the lesson messages of the teachers sent to the students who attended their lessons.  

* **Mark all as read** will make unread messages marked as read 
* Messages are arranged in descending order based on date and time 

***

![message screenshot](https://gyazo.com/f66e232d610ffd07bd8ae0c16b533e93.png)

</a>

*** 

**MESSAGE DETAILS**

Shows more detailed description of the lesson message when clicked. Should display the course/category, lesson contents, page, word and comment from the teacher. 

```
* Translate feature will only translate comment from one language to
  another and vice versa 
* Hide previous or next button if there are no previous or next message 
```
***

![message details screenshot](https://gyazo.com/91aec9a54dc584adc8ecb45a6a43a770.png)

*** 
 
## FROM NATIVECAMP 

1. [Announcement](#announce)
1. [Coin receiving box](#coin)
1. [Campaign information](#campaign)
1. [Inquiry](#inquiry)

*** 
<a name="announce">

### 1. Announcements

Show the count for all the unread announcements. Mark all as read will make unread announcements as read. Depending on the language settings, announcements will vary _(see example below)_.

* Page display limit is 10 
* Announcements are arranged in descending order based on id, display date and kbn. 

***

**Controller Name:** `MobappController/announcements` 

|JPY Users|non-JPY Users|
|:---:|:---:|
|![jpy users](https://gyazo.com/ff1daca62a262b4279a3e5c1791eab9f.png)|![non-jpy users](https://gyazo.com/67a708d60b9319133c3539dba03f58a6.png)|

*** 

**ANNOUNCEMENT DETAILS**

Once user opens the announcement details, mark the announcement as read. Decrement the count of unread message by 1. 

* If the token is empty, redirect user to the index page `/mobapp/index`
* If id is null, redirect to `/mobapp/announcements`
* If its not an announcement, redirect to `/mobapp/announcements`

*** 

**Controller Name:** `MobappController/announcementsDetails` 

![announcement detail](https://gyazo.com/6a49e74818e949fc29ee8c03fba1d91c.png)

</a>

*** 

<a name="coin">

### 2. Coin Receiving Box 

User can view the amount of coin refill and how much they have receive (receive history).  Activate the **coin refill** button under the following conditions: 

```
* During free trial period 
* User's current coin amount is 0 
```

![coin receiving box](https://gyazo.com/645eaacb3e08c51e9bb17657532b988e.png)

*** 

**COIN PAGE**

Display the banner if the user is on free trial period. Depending on the membership type, the purchase coin button can be disabled or enabled. 

![coin page](https://gyazo.com/8309db6941cae8eb473e5c258dc38730.png)

*** 

**DURING RESERVATION (INSUFFICIENT COIN)**

Show this modal if these conditions are applicable: 

```
* There is not enough coin during reservation 
* During free trial period 
* Users who not applied for a Refill today
```

*** 

![during reservation](https://gyazo.com/d2a180eaf8fd03f7770d14d617160c8b.png)

</a>

*** 

<a name="campaign">

### 3. Campaign Information

Displays current/ existing campaigns which allow the NC app users to earn extra coins. Each campaign redirects the user to the campaign information page. 

![discounts and coupons](https://gyazo.com/c65182f2e45c486b37adbdac00c6e5e5.png)
![discounts and coupons](https://gyazo.com/fdf0d1c703b09f043f26bc18fc37e880.png)

</a>

*** 

<a name="inquiry">

### 4. Inquiry

Shows the inquiry history of user. Users are also allowed to create a new inquiry which will reflect on the page afterwards. [see inquiry and inquiry history](https://github.com/VJSOL/NativeCamp/wiki/%5BUser%5D%5BMobApp%5D-Inquiry)

</a>

<br />

[Back to TOP](#top)
