
*** 

## LINKS 

1. [Reservation Lesson Rules](#reservationlesson)
1. [Booking a Lesson](#booking)
      * [Before Lesson Reservation](#before)
      * [During Lesson Reservation](#during)
      * [After Lesson Reservation](#after)
1. [Cancellation of Reserved Lesson](#lessoncancellation)
 
 
***

<a name="reservationlesson">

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
* Callan Level Check Test is not applicable for Request for Lesson [`screenshot`](https://gyazo.com/0b3dad43fc82a5e0f9318a2a6ecc8983.png)
* After the level check test, students can avail the [`Callan Half Free Campaign`](https://gyazo.com/c8c2b45e48039b88ac7ef82378ef1e59.png)
* Business and Kids Callan Course don't require **`Level Check Test`** but will need purchase of teaching materials. 
* Only an eligible Karan Teacher can provide a Callan lesson. Once a reservation has been made, students cannot change the teaching materials. 
* Demo is presented if check test ends early. 
* After the lesson, results will be communicated via message from the teacher. [`screenshot`](https://gyazo.com/3f7256760d9a56050cdb06e38f430ed4.png)

**Eiken** 
* Members during the 7-day free trial are **`NOT ELIGIBLE`**.

</a>

*** 

<a name="booking">

## 2. Booking a Lesson 

Booking lesson fees vary on instructor's skills and expertise. 

* Students who are not logged in will see this [`display modal`](https://gyazo.com/268da6e4df0619a4b0c9c37367dea93a.png).
* Instructors who lack some special teaching material badges will have this [`display modal`](https://gyazo.com/98418169f7eebd061dab98fa1c6ca559.png) on their profile.  
* Free members can expect to receive this [`display modal`](https://gyazo.com/a4b1d6b5d64774ad91a1b01db8a7c7f3.png) 

**Other Scenarios:** 

|Scenarios|Expected Results|
|:---:|:---:|
|_teacher has no data_|redirect the student to `/mypage?err=invalid_teacher`|
|_no chat hash_|redirect student to `/mypage?err=no_lessononair`|
|_empty chat hash_|redirect student to `/mypage?err=no_lesson_onair_chathash`|
|_fail membership type_|redirect student to `/payment/payment_credit_register` |
|_free users_|redirect student to `/plan/trial`|
|_user not login_|[`expected page view`](https://gyazo.com/3a8e0fee4a579a991e9b72d608387720.png)|

*** 

<a name="before">

### 2.1 Before Lesson Reservation 
 
**STEP 1: Finding a Teacher and Preferred Slot** 
* Student can search teachers on dashboard (`/mypage`) or Instructors List (`/waiting`). 
* On Teacher's profile, student selects [`Reserve`](https://gyazo.com/ce4599e64f00bf18372a5998bb64d6fa.png) button. Page jump to [`instructor's schedule`](https://gyazo.com/eac8c32093673ab50fa8511ef4388fb3.png) and student chooses the preferred timeslot. 

*** 

**STEP 2: Change Teaching Materials** 

Students won't be allowed to change the teaching materials, especially if they are not supported by the instructor. [`Example`](https://gyazo.com/e05adc062b930939e2cd6b7b69cff16e.png)

![change teaching materials](https://gyazo.com/ab217264164709845cba690d94ffde67.png) 

*** 

**STEP 3: Alternative Teacher**

<img src="https://gyazo.com/08b9c89b29c4d79625a8229c173756e1.png" alt="alternativeteacher" width=650 />

***  

**STEP 4: Confirmation of Reservation Details**

<img src="https://gyazo.com/d7506977f0d5deee09265afafc3f8f25.png" alt="confirmation" width=650 />

*** 

_Two possible results after confirmation:_

* [`Reservation Fail Screenshot`](https://gyazo.com/22bbc763028eb27ab834360f8f890d9a.png) -  This happens if the reservation acquisition is 10 minutes less before the lesson start time. Student failed to booked a lesson. 

* [`Reservation Success Screenshot`](https://gyazo.com/c866ac3ff2d1648a4503fdd30e129ca7.png) - If the reservation acquisition is 7 days before to 10 minutes before the lesson start time, the student can book a lesson. Booking is done.  

</a>

*** 

<a name="during">

### 2.2 During Lesson Reservation 

Once the time arrives, students will be asked to enter the class. 

![lesson start before](https://gyazo.com/75fbfcf07ec4f4f89507949833e84514.png)

*** 

**Lesson Starts**

Once a lesson starts, there are three(3) possible things that might happen: 

* [Lesson Finish](#lessonfinish) - Lesson is completed. Everything went smoothly and there are no problems. 
* [Lesson Fail](#lessonfail) - Lesson fails for some reasons. Reserved lesson won't unable to proceed.  
* [Lesson Cancel](#lessoncancel)- Student decided to exit while the class is going on.  

*** 

**Controller Name:** `ClassController` &nbsp; **Routes:** `/class`

<img src="https://gyazo.com/89136cf780da4c3c2ec40969333463b6.png" alt="classstarts"  width=750 height=450 />

*** 

**Settings**

* [`Reconnect button when you need help`](https://gyazo.com/c12e711be53173c44bc491b052f611ad.png) - display dialog which suggest clicking the `reconnect button` for network-related issues 
* [`Lesson Countdown`](https://gyazo.com/f176980ae8ee9e7fb3110bb8368c0eaf.png) - during the last seconds of the lesson, a countdown will be on display
* [`Layouts and Lesson Timer`](https://gyazo.com/35b12b381be8d8e281c918bd23cd137d.png) - there are six possible layouts for arranging the view to students liking 
* [`About Audio Playback Trouble`](https://gyazo.com/8ab27a25d8e3aa500d048ee294520aa9.png)- explains the tips on audio playback-related problems 

*** 

**Side Menus**

* [`Teacher's Image with Chatbox`](https://gyazo.com/626d9393399e7d3478cbf81ea3340608.png) - teacher's image and chat box 
* [`Change Teaching Materials`](https://gyazo.com/478b858557e432d0174aa4aed2ea69c8.png) - changing the teaching material also changes preview display at the right screen
* [`Memo`](https://gyazo.com/3df4192a42274e9de287e0665d5bda2f.png) - students can write down notes which they can review on or after a lesson
* [`Translation`](https://gyazo.com/9c93b35bb8591e10dae07ea39adc52c2.png) - lets the students translate words or sentences from one language to another 
* [`Help`](https://gyazo.com/512687572496e8f33858008ec2a43b54.png) - provides solutions on common audio and other communication problems 
* [`Help Phrase`](https://gyazo.com/593565f649d25017f4c415d944190874.png) - contains frequently used words and their corresponding Japanese translations 
* [`Font Size`](https://gyazo.com/4f09a8556348ac8ef13db882e0794dee.png) - allows user to adjust the font size of chat box from small to large or vice versa 

</a>

***

<a name="after"> 

### 2.3 After Lesson Reservation 

<a name="lessonfinish">

* **Lesson Finished**

A lesson is completed when there are no problems on both sides (student and the teacher). After this, questionnaires will follow next. 

**Controller Name:** `LessonFinishController` &nbsp; **Routes:** `/lesson-finish/*`

<img src="https://gyazo.com/26bb1a3d9a046d5803600255582176a8.png" alt="lessonfinish" width=650 /> 

*** 

**Questionnaires:**

> Question 1: **How was the Communication Status**
  
<img src="https://i.gyazo.com/17130b93ebf020613c6c9ff596facefc.png" alt="communication" width=650 height=520 />

*** 

> Q2: **How was the Content of the Teaching Material**

<img src="https://gyazo.com/b346ffdf4b88b1e1948a832c07435527.png" alt="content" width=650 height=320 />

*** 

> Q3: **How was the Teacher taught** 

<img src="https://gyazo.com/b3b7f40f9ae973b1922b9915567e2f74.png" alt="teacherrate" width=650 height=550 />

*** 

**Thank You for the Cooperation**

Students can choose between changing or not changing the [`teaching material selection`](https://i.gyazo.com/050514273058476a27bac454abc1e97d.png) which will be use in the next lesson. 

<img src="https://gyazo.com/f1e74ef756bb80fbb6969a94fdee6a0f.png" alt="cooperation" width=650 height=320 /> 
 
***  

**Thank You for the Lesson** 

![thank you for the lesson](https://gyazo.com/d711731975c44d0f650a2dfe7423d24c.png) 

</a>

*** 

<a name="lessonfail">

* **Lesson Failed**

A lesson is failed when there are problems that occur before or during the lesson. 

**Controller Name:** `LessonFailController` &nbsp; **Routes:** `/lesson-fail/*`

![lesson fail](https://gyazo.com/5a71b290768231b70d8aa9acdf8ad0bd.png) 

*** 

_Communication Error:_

If the lesson fails due to communication error on the teacher's side, [`Coin return policy`](https://gyazo.com/d67113214fca6c8299e78c24fb0dd4dc.png) is applied. 

<img src="https://gyazo.com/9371e733d714b6ce6e3f0b3595e46be5.png" alt="communicationerror" width=650 height=320 />

</a>

*** 

<a name="lessoncancel">

* **Lesson Cancelled** 

Student decided to exit the class. Upon exiting, questionnaires are provided which will require answers. 

<img src="https://gyazo.com/884008a6274886a3c88179003ed8ac60.png" alt="lessoncancel" width=650 />

</a>

</a>

*** 

<a name="lessoncancellation">

## 3. Cancellation of Reserved Lesson 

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

_Other scenarios involved:_

* When reserved lesson fails due to communication problems, [`coin return policy`](https://gyazo.com/4db846e655c82e6422fd6e90622714be.png) is followed. 
* When student is not satisfied with the lesson, [`coinback guarantee campaign`](https://gyazo.com/02e60cb37e6a358575a896f08f43c1ea.png) is followed. 

*** 

### 3.3 Admin Cancellation

Student booked a lesson and admin cancels the reservation. Depending on the length of cancellation, coin return plus apology coin varies. 

|Admin Cancellation|Coin Return|Apology Coin |
|:---:|:---:|:---: | 
|Admin Cancellation (0-1)| :heavy_check_mark: | :heavy_check_mark:  | 
|Admin Cancellation (1-12), (12-24) and (24-)| :heavy_check_mark:  |:x:| 


</a>

<br />

[Back to TOP](#top)

