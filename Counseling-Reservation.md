*** 
<a name="top">

## LINKS 

1. [Counseling Reservation Rules](#reserverules)
1. [Counseling Reservation](#book)
     * [Before a Consultation](#before)
     * [During a Consultation](#during)
     * [After a Consultation](#after)
1. [Cancellation of Consultation](https://github.com/VJSOL/NativeCamp/wiki/Reserved-Lesson-%28Booking-Lesson%29/#lessoncancellation)

</a>

*** 

<a name="reserverules">

## 1. Counseling Reservation Rules

![`Counseling Reservation Rules`](https://gyazo.com/9898b24b5d0b9f7079170c43694365de.png)

_Additional Note:_ 

* Counseling supports four (4) consultations
* Students can choose the Guide to Teaching Materials for explanation of the CALLAN Method
* [`More Guidelines`](https://i.gyazo.com/90e112f6ea4f30de0fc61a0b5f0749d1.png)

</a>

*** 

<a name="book">

## 2. Counseling Reservation 

Same with lesson reservation, here are some possible scenarios that might occur: 

**Possible Scenarios:** 

|Scenarios|Expected Results|
|:---:|:---:|
|_teacher has no data_|redirect the student to `/mypage?err=invalid_teacher`|
|_no chat hash_|redirect student to `/mypage?err=no_lessononair`|
|_empty chat hash_|redirect student to `/mypage?err=no_lesson_onair_chathash`|
|_fail membership type_|redirect student to `/payment/payment_credit_register` |
|_free users_|redirect student to `/plan/trial`|

*** 

<a name="before">

### 2.1 Before a Consultation 

**STEP 1: Finding a Schedule**

Students can Go to Counselor's Schedule on [`Counselor's Detail`](https://github.com/VJSOL/NativeCamp/wiki/About-Counseling#counselor-detail) and choose the available timeslots. 

<img src="https://gyazo.com/b7024ac6225fa82ec1cb557f5a2dcb58.png" alt="counselorschedule" width=590 />

***

_Consultation Fee:_
* Consultation is FREE once a month. No coin is required. 
* Consultation done more than twice a month will require 100 coins. 

 ![100 coins are required](https://gyazo.com/ffd32d002f02a0911e9655d743e4bb54.png) 

*** 

**STEP 2: Counseling Data Sheet Form** 

**Enter Data**
  
Once a slot is chosen, a counseling sheet is prepared which will require answers for all required fields, else it will return this display message **`"Required fields. Please select." ("必須項目です。選択してください。")`**

<img src="https://gyazo.com/3e41410d73c32df86606edc8a45ba966.png" alt="enterdata" width=590 />

*** 

**Confirm the Entered Data**

This displays all the entered data from the sheet which allow users to review all the fields before proceeding to the consultation reservation. 

![confirm entered data](https://gyazo.com/c629bbbec08bf21cb16a4254f5131277.png)

*** 

**STEP 3: Complete the Reservation** 

There are two possible results after confirming the counseling data sheet form: 

* [`Booking is Done`](https://gyazo.com/1a131a8636e3e00f501493bd551e9e5d.png) - Reservation acquisition is 7 days before to 10 minutes before the lesson start time. Consultation is reserved. 
* [`Reservation Error`](https://gyazo.com/53d303674e8781f7ee8e6b2dca2a2345.png) - If the reservation is below 10 minutes prior to the start of consultation, the booking reservation will be cancelled.

</a>

***

<a name="during"> 

### 2.2 During a Consultation

**Time for Lesson**

Once the scheduled time arrives, this modal will display on the student's screen.  

<img src="https://gyazo.com/12ed1072807a0ca7adc380796e7cbff8.png" alt="reservationerror" width=590 />

*** 

**Lesson Was Completed**

This would be the initial display before the user proceeds or starts with the consultation. 

<img src="https://gyazo.com/dc0a722de3244344bd29e0b580e93b85.png" alt="lessoncompleted" width=590 height=550 />

***
 
**Start of Consultation**

Once a counseling starts, there are three(3) possible things that might happen:

* [Consultation Finished](#finish) - Consultation is completed. Everything went smoothly and there are no problems.
* [Consultation Failed](#fail) - Consultation fails for some reasons. The class won't unable to proceed.
* [Consultation Cancelled](#cancel)- Student decided to exit while the class is going on.

*** 

**Controller Name:** `ClassController` &nbsp; **Routes:** `/class` 

<img src="https://gyazo.com/5ab70589a3d363438ec69882a3b8afe4.png" alt="counselingstart" width=850 height=500 />

*** 

**Settings**

* [`Reconnect button when you need help`](https://gyazo.com/c12e711be53173c44bc491b052f611ad.png) - display dialog which suggest clicking the `reconnect button` for network-related issues 
* [`Lesson Countdown`](https://gyazo.com/f176980ae8ee9e7fb3110bb8368c0eaf.png) - during the last seconds of the lesson, a countdown will be on display
* [`Layouts and Lesson Timer`](https://gyazo.com/35b12b381be8d8e281c918bd23cd137d.png) - there are six possible layouts for arranging the view to students liking 

*** 

**Side Menus**

* [`Change Teaching Materials`](https://gyazo.com/478b858557e432d0174aa4aed2ea69c8.png) - changing the teaching material also changes the preview display at the right screen
* [`Memo`](https://gyazo.com/3df4192a42274e9de287e0665d5bda2f.png) - students can write down notes which they can review on or after a lesson
* [`Translation`](https://gyazo.com/9c93b35bb8591e10dae07ea39adc52c2.png) - lets the students translate words or sentences from one language to another 
* [`Help`](https://gyazo.com/512687572496e8f33858008ec2a43b54.png) - provides solutions on common audio and other communication problems 
* [`Help Phrase`](https://gyazo.com/593565f649d25017f4c415d944190874.png) - contains frequently used words and their corresponding Japanese translations 
* [`Font Size`](https://gyazo.com/4f09a8556348ac8ef13db882e0794dee.png) - allows user to adjust the font size of chat box from small to large or vice versa 

</a>

**** 

<a name="after">

### 2.3 After a Consultation

<a name="finish">

* **Consultation Finished**

If the consultation ends smoothly, this would be the expected display result on student's PC. 

**Controller Name:** `LessonFinishController` &nbsp; **Routes:** `/lesson-finish/*`

<img src= "https://i.gyazo.com/d3024ad7ce774a809272e7036982ffda.png" alt="lessonfinished" width=590 />

*** 

**Questionnaires:**

> Question 1: **How was the Communication Status**

<img src="https://i.gyazo.com/806eb8bfe57eb2115cee1125cfe971dd.png" alt="q1" width=590 />

*** 

> Question 2: **How was the Content of the Teaching Material**

<img src="https://i.gyazo.com/149cb4a8ef61991164cd39d56522e69c.png" alt="q2" width=590 />

*** 

> Question 3: **How was the Teacher Taught**

<img src="https://gyazo.com/99679ab2d2dc59b6998bea74b6688d1f.png" alt="q3" width=590 />

*** 

**Thank You for the Cooperation**

<img src="https://gyazo.com/3bac095ea6dc74940640de3bd42d4058.png" alt="thankyou" width=590 />

*** 

**Thank You for the Lesson**

<img src="https://i.gyazo.com/e9cc1570f2d3122f9dc17e930c15c507.png" alt="lesson" width=590 />


</a>

*** 

<a name="fail">

* **Consultation Failed**

A counseling is considered failed if there are problems on or during lesson. 

**Controller Name:** `LessonFailController` &nbsp; **Routes:** `/lesson-fail/*`

<img src="https://gyazo.com/5a71b290768231b70d8aa9acdf8ad0bd.png" alt="consultationfail" width=590 />

*** 

_Communication Error:_

If the lesson fails due to communication error on the teacher's side, [`Coin return policy`](https://gyazo.com/d67113214fca6c8299e78c24fb0dd4dc.png) is applied. 

<img src="https://gyazo.com/9371e733d714b6ce6e3f0b3595e46be5.png" alt="communicationerror" width=590 />

</a>

***

<a name="cancel">

* **Consultation Cancelled**

Students decided to exit the consultation. Once they exit, questionnaires will follow next. _(Refer to the questionnaires above)_

<img src="https://gyazo.com/3dd94b18157faa45444a40874964bf51.png" alt="lessoncancel" width=590 />

</a>

</a>

</a>

<br />

[Back to TOP](#top)
