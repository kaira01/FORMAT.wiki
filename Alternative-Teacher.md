***
<a name="top">

## LINKS 

<details><summary>Alternative Teacher</summary><p>

1. [Summary](#summary)
1. [Scope and Limitation](#scope)
1. [Sub/ Alternative Teacher Qualifications](#sub)
1. [Priority Conditions](#priority)
1. [Coin Return Policy](#coin)
1. [Teacher's Penalty Conditions](#teacher)
1. [Affected Campaigns](#campaigns)
1. [Possible Affected Routes](#routes)

</details></p>

*** 
</a>
<a name="summary">

## Alternative Teacher (NC-4749)

### 1. Summary 

Student booked a lesson. _Teacher or Admin cancellation_ occurs. **DEFAULT** is [`“I do request for the substitute teacher”`](https://gyazo.com/d7746c6f9aec5f79d6175343cd4d48c8.png) unless the student decides not to have a substitute teacher. 

> Email notification is sent to both the sub-teacher and the student _(follows same template when a lesson is reserved)_

> Instead of double coins, reservation coin will only be returned. 

</a>

*** 
<a name="scope">

### 2. Scope and Limitation
* Blocked teachers (done by teacher or student) are **EXCLUDED** 
* On Student, all membership types even _corporate_ and _free trial_ are **INCLUDED**. 
* On Teacher, all tutor categories _except_ those whose: 
   * Counseling Flag = ON
   * Stealth Flag = ON
   * Test Flag = ON 

</a>

*** 

<a name="sub">

### 3. Sub/ Alternative Teacher Qualifications 
* Should have the same schedule open and available as the schedule reserved
* Should have the textbook badge for the textbook chosen in the reservation
* Should have the same coin value with the coin used for reservation
* Should have more than 100 lessons conducted
</a>

***

<a name="priority">

### 4. Priority Conditions
In the case of having many possible sub-teachers, priority order is followed:

Priority #1: Teacher with the **`HIGHEST AVERAGE RATING`** <br />
Priority #2: If 2 or more teachers have the same rating, the **`HIGHEST NUMBER OF LESSONS`** is followed. <br />
Priority #3: If 2 or more teachers have the same number of lessons, **`ALPHABETICAL ORDER`** is followed based on teacher's name. 

</a>

***

<a name="coin">

### 5. Coin Return Policy 

_Important Note:_ If there is no available sub-teacher: 

* Return the coin consumed for reservation.
* Generate 100 coins as apology coin. (If no coin was used in reservation, still generate 100 coins as apology)

*** 

**Based on Availability**

**Controller Name:** `UsageController/reservation_rules`

<img src="https://gyazo.com/16ba56d22628ab1ea72ac2ff84bfe57d.png" alt="coinreturn" width=650 />

*** 

**Based on Cancellation**

1. If alt teacher **CANCELS/ AUTO-CANCELS**, _apology coin_ is provided 
1. All lesson for Alternative Teachers will be considered as **FREE** since we will be returning the reservation coin right after reserved teacher cancels

</a>

*** 

<a name="teacher">

### 6. Teacher's Penalty Conditions 

|Conditions|Lesson Status|Teacher's Penalty Status|
|:---:|:---:|:---:|
|_Teachers become sub-teachers BELOW 10 mins before lesson starts_|LESSON IS AUTOMATICALLY CANCELLED| (:x:) Penalty |
|_Teachers become sub-teachers GREATER THAN 10 mins before lesson starts_|LESSON IS AUTOMATICALLY CANCELLED| (:heavy_check_mark:) Penalty |

</a>

*** 

<a name="campaigns">

### 7. Affected Campaigns
1. **FREE POPULAR TEACHER CAMPAIGN** 

   * On free popular teacher campaign, if both the reserved teacher and alt teacher cancels, (coin return + apology coin) is given 

<br /> 
 
2. **CALLAN HALF-PRICE CAMPAIGN**  

   * On callan half price campaign, if the reserved teacher CALLAN HALF is ON, sub-teacher must also be ON. 

</a>

*** 

<a name="routes">

### 8. Possible Affected Routes  

> USER
* /user/lesson-reservation
* /user/coin

<br />

> TEACHER
* /teacher/ Reservation tab
* /teacher/ Payment statements / penalty and incentives 

<br />

> ADMIN
* /admin/appointment-information 
* /admin/instructor-attendance 
* /admin/point-history 
* /admin/PaymentReceivableReservation
* /admin/reservation-incentive 

</a>

<br />

[Back to TOP](#top)