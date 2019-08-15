```
//if the teacher is on standby but the timeslot is almost over https://gyazo.com/0bd720291428fa6349342ce95cfcb7b9.png 
//after the callan lessons, check the issuance of certificate attendance (/certificate)

``` 

*** 

## LINKS 

1. [Reservation Lesson Rules](#reservationlesson)
1. [Booking a Lesson](#book)
      * [Before Lesson Reservation](#before)
      * [During Lesson Reservation](#during)
      * [After Lesson Reservation](#after)
1. [Cancellation of Lesson](#lessoncancellation)
 
 
***

## 1. Reservation Lesson Rules

As stated in [`Reservation Lesson Rules`](https://gyazo.com/5b0a4495ccb47397c2f4730f96862f73.png), here are some pointers that students have to consider when booking a lesson. 

|Lesson Rules|Description| 
|:---:|:---:|
|_Reservation Acquisition_|**`7 days before to 10 minutes before the lesson start time`**|
|_Maximum Number of Reservations_|**`Up to 20 times per day`**||
|_Maximum Number of reservations with the same teacher_|**`Up to 4 lessons per day`**|
|_Maximum Number of Cancellations_|**`Up tp 3 times per day`**|
|_Change Reservation Details_| :heavy_check_mark: -  **`Change Teaching Materials`** <br /> :x: - **`Change Reservation Date and Instructor`** |
|_Late or Missed Reserved Lessons_|[`screenshot`](https://i.gyazo.com/57204a2fdee01dcf8a98b8476c28ad7c.png)|

*** 

### 1.1 Course/ Teaching Materials Condition

**Callan Reservation**

* Students who have not yet taken the Callan Method will have to take the **`Callan Level Check Test`** first. No textbooks are required and **`0 coins`** will be consumed. 
* After the level check test, students can avail the [`Callan Half Free Campaign`](https://gyazo.com/c8c2b45e48039b88ac7ef82378ef1e59.png)
* Business and Kids Callan Course don't require **`Level Check Test`** but will require purchase of teaching materials. 
* Only an eligible Karan Teacher can provide a Callan lesson. Once a reservation has been made, students cannot change the teaching materials. 
* Demo is presented if check test ends early. 
* After the lesson, results will be communicated via message from the teacher. 

**Eiken** 
* Members during the 7-day free trial are **`NOT ELIGIBLE`**.

*** 

## 2. Booking a Lesson 

* Booking lesson fees vary on instructor's skills and expertise. 
* Students who are not logged in will see this [`display modal`](https://gyazo.com/268da6e4df0619a4b0c9c37367dea93a.png).
* Instructors who lack some special teaching material badges will have this [`display modal`](https://gyazo.com/98418169f7eebd061dab98fa1c6ca559.png) on their profile.  
* Free members can expect to receive this [`display modal`](https://gyazo.com/a4b1d6b5d64774ad91a1b01db8a7c7f3.png) 

**Other Scenarios:** 

|Conditions|Expected Results|
|:---:|:---:|
|_check whether user has been blocked or not_| redirect to `(/waiting/)`|
|_no instructor ID in onair data_|redirect to `(/)`|
|_overlapping reservation_ |redirect to `(/waiting/detail/)`|

*** 

### 2.1 Before Lesson Reservation 
 
**STEP 1: Finding a Teacher and Preferred Slot** 
* Student can search teachers on dashboard (`/mypage`) or Instructors List (`/waiting`). 
* On Teacher's profile, student selects [`Reserve`](https://gyazo.com/ce4599e64f00bf18372a5998bb64d6fa.png) button. Page jump to [`instructor's schedule`](https://gyazo.com/eac8c32093673ab50fa8511ef4388fb3.png) next. 

*** 

**STEP 2: Change Teaching Materials**

![change teaching materials](https://gyazo.com/ab217264164709845cba690d94ffde67.png) 

*** 

**STEP 3: Alternative Teacher**

<img src="https://gyazo.com/08b9c89b29c4d79625a8229c173756e1.png" alt="alternativeteacher" width=650 />

***  

**STEP 4: Confirmation of Reservation Details**

<img src="https://gyazo.com/d7506977f0d5deee09265afafc3f8f25.png" alt="confirmation" width=650 />

*** 

**Reservation Fail** 

If the reservation acquisition is less than 10 minutes, the student won't be able to book a lesson.  

<img src="https://gyazo.com/22bbc763028eb27ab834360f8f890d9a.png" alt="reservationfail" width=650 />

***  

**Reservation Success** 

If the reservation acquisition is 7 days before to 10 minutes before the lesson start time, the student can book a lesson. Booking is done.  

<img src="https://gyazo.com/c866ac3ff2d1648a4503fdd30e129ca7.png" alt="reservationsuccess" width=650 />

*** 

### 2.2 During Lesson Reservation 
```
* 5 minutes before the lesson starts notification > on teacher and member side (there's supposed to be a display msg here)
* display modals for the member > refer to sudden  lesson for reference
* what if the alternative teacher comes in ? 
* lesson finish > make sure there are no problems during this stage
* lesson fail > try to create cases that will ensure a failed lesson 
* lesson cancel > student exits the class 

FINISH PATTERN (can be used as reference for some scenarios) mostly works after a lesson is finished !!
0 LESSON UNFINISHED 
1 LESSON FINISHED 
2 TEACHER EXIT 
3 TEACHER TIMED OUT 
4 STUDENT EXIT
5 STUDENT TIMED OUT 
6 STUDENT FORCED DISCONNECTION 

```

*** 

### 2.3 After Lesson Reservation 

```
* typically popup modals appear > refer to sudden lesson for reference 

```

*** 

## 3. Cancellation of Lesson 

### 3.1 Member Cancellation

Student booked a lesson and cancels the reservation. Depending on the length of cancellation, coin return is possible or not possible. 

![coin return](https://gyazo.com/d5d448cbc518e5aa8ebbc4927965fc0e.png) 

*** 

### 3.2 Teacher Cancellation

Student booked a lesson and teacher cancels the reservation. Depending on the length of cancellation, coin return plus the apology coin varies. 

|Teacher Cancellation | Coin Return| Apology Coin | 
|:---:|:---: | :---:|
|Teacher's Auto Cancellation| :heavy_check_mark: | :heavy_check_mark:  | 
|Teacher's Cancellation (0-1)| :heavy_check_mark:  | :heavy_check_mark: | 
|Teacher's Cancellation(1-12), (12-24) and (24-)| :heavy_check_mark:| :x:  | 

***

> **Alternative Teacher** 

![alternative teacher](https://gyazo.com/7ed54d858b52c0bd24b21098add9d438.png)

_Other conditions involved:_

* When reserved lesson fails due to communication problems, [`coin return policy`](https://gyazo.com/4db846e655c82e6422fd6e90622714be.png) is followed. 
* When student is not satisfied with the lesson, [`coinback guarantee campaign`](https://gyazo.com/02e60cb37e6a358575a896f08f43c1ea.png) is followed. 

*** 

### 3.3 Admin Cancellation

Student booked a lesson and admin cancels the reservation. Depending on the length of cancellation, coin return plus apology coin varies. 

|Admin Cancellation|Coin Return|Apology Coin |
|:---:|:---:|:---: | 
|Admin Cancellation (0-1)| :heavy_check_mark: | :heavy_check_mark:  | 
|Admin Cancellation (1-12), (12-24) and (24-)| :heavy_check_mark:  |:x:| 

*** 

<img src="https://gyazo.com/884008a6274886a3c88179003ed8ac60.png" alt="cancelduring" width=535 />


**Possible Scenarios:**

|Condition|Expected Result|
|:---:|:---:|
|_teacher has no data_|redirect the student to `/mypage?err=invalid_teacher`|
|_no chat hash_|redirect student to `/mypage?err=no_lessononair`|
|_empty chat hash_|redirect student to `/mypage?err=no_lesson_onair_chathash`|
|_fail membership type_|redirect student to `/payment/payment_credit_register` |
|_free users_|redirect student to `/plan/trial`|
|_user not login_|[`expected page view`](https://gyazo.com/3a8e0fee4a579a991e9b72d608387720.png)|


```

*** 



*** 
Callan lesson cancellation (teacher's auto cancellation) > https://gyazo.com/279249b10bf54e2205a73f4de0c95166.png 
