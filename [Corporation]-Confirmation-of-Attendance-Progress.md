<a name="top">

## Confirmation of Attendance Progress 

Corporate representative can check the members lesson attendance. Details are arranged in descending order based on Member ID. Page limit is **`20`**.  

1. [Search](#search)
1. [Add Coin](#addcoin)
1. [View Details](#details)
1. [Printing](#printing)

</a>

***

```
on total lesson time , is student cancellation during the lesson counted? 

```

**Controller Name:** `CorporationController/lesson_progress` &nbsp; **Routes:** `/corporation/lesson-progress`

![attendance progress](https://gyazo.com/d13350a2438d5d1bc71c9667fad2c059.png)
![attendance progress](https://gyazo.com/29ee3fdeb58a9667a3fc169a6ead7091.png)


*** 

<a name="search">

### 1. Search 

Returns corresponding values based on the entered data including the count of affected data. If there are no results for the search value, system displays **`No Data`**. 

_Example:_

![example screenshot](https://gyazo.com/f376eff58dc77f5a0fb0f1c04faf4d81.png)

</a>

***

<a name="addcoin">

### 2. Add Coin 

Representatives can distribute the coin to the **Corporate Standard Users ONLY**. Adding coins pop open this display modal: 

|Possible Scenarios|Expected Output|
|:---:|:---:|
|_not enough coins_| returns message: "There are not enough coins" |
|_coin amount is below 100 or not in hundreds_|returns message: "Enter the number of coins to be distributed (100 coin units)"|

<br />

<img src="https://gyazo.com/a876a06834db06484033846246522304.png" alt="add" width=1000 />

</a>

***
<a name="details">

### 3. View Details 

Displays the lesson history of a corporate member. Representatives can view the display anytime.    

* Page limit is **`14`** 
* Arranged in Descending Order based on Attendance date

**Controller Name:** `CorporateLessonHistoryController` &nbsp; **Routes:** `/corporation/lesson-history` 

![view details](.png)

</a>

*** 

<a name="printing"> 

### 4. Printing

Opens a new tab which allow the representative to print a copy of all corporate members. 

**Controller Name:** `CorporateLessonHistoryController/print_lesson_history` &nbsp; **Routes:** `/corporation/print-lesson-history`

![printing](.png)

</a>

<br />

[Back to TOP](#top)