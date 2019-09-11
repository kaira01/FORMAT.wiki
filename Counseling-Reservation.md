
***
<a name="top">

## LINKS 

1. [Overview](#overview)
1. [Home/ Office Based to Counselors](#counselors)
1. [Cancellation of Counseling Reservation](#cancel)
1. [Starting a Lesson](#start)
1. [Member Information Menu (During Counseling Reservation)](#memberinfo)
1. [Possible Scenarios](#scenarios)

</a>

***

## Counseling Reservation

<a name="overview">

### I. Overview   

* **Rules of Lesson Reservation** is applicable to counseling.   
* Booking fee is **Free Once a Month**. If reservation is done more than once within a month, fees would be **100 NCC/ reservation**. 
* Students who have taken the counseling once will be able to make a reservation once again for free after the next monthly fee settlement.
* **7-day Free Trial users** can also avail of the counseling reservation 
* There is **No Alternative Teacher** for counseling reservation 
* Default language is **Japanese** 

***

**Reservation and Cancellation Rules** 

|Lesson Rules|Description|
|:---:|:---:|
|Maximum Number of Reservations| 20 lessons|
|Reservation| 4 lessons per day for a counselor|
|Maximum Number of Cancellation|3 Cancellations per day|

<br />


_Counselor's Page:_

![counselors full page view for office based](https://gyazo.com/d03ca4393ba7ff39c73e5d9f450b0b7c.png)  

</a>

***

<a name="counselors">

### II. Home based/ Office Based Teachers to Counselors 

By changing the Counseling Flag from OFF to ON (regardless of tutor's category), teachers can become COUNSELORS. 

**Controller Name:** `InstructorManageController` &nbsp; **Routes:** `admin/instructor-manage`
<img src="https://gyazo.com/d1239ab4b7690809faf7c89b4ddc0d4b.png" alt="teachertocounselor" width=1000 />

***

For new counselors, their order is posted as **`Not Yet`**. They are automatically placed at the bottom of the list. If their Stealth Flag = ON, they will remain HIDDEN on the list. 

**Controller Name:** `CounselorController` &nbsp; **Routes:** `admin/counselor-list`
<img src="https://gyazo.com/8aca0fc02ff8301e6477bb09c484707e.png" alt="counselorlist" width=1000 />
<img src="https://gyazo.com/9aedf32b92768f8989a4e0d43d5f532c.png" alt="counselorlist" width=1000 />

</a>

*** 

<a name="cancel">

### III. Cancellation of Counseling Reservation  

_Note:_ **`Teacher Auto Cancellation`** is the ONLY cancellation type applicable to Office Based Counselors. 

|Cancellation Type|Expected Result|
|:---:|:---:|
|Student Late Cancellation |Counselor receives notification email. Cancelled Time is CLOSED and DISABLED |
|Student's Cancellation(0-1), (1-12), (12-24) & (24-)|Counselor receives notification email. Cancelled TIME is still AVAILABLE until TIME expires|
|Admin Cancellation (0-1), (1-12), (12-24) and (24-)|Cancelled TIME is OFF |<br />


**Teacher Cancellation**

* Cancellation done by Home Based Counselor involve penalties. Penalties vary depending on the rank ID and the basic amount ID set by the Admin. 
* If both the counselor and the student fails to attend the lesson, the status would automatically be **`Teacher Auto Cancellation`**

_Example:_ (Rank ID is 18 and Basic Amount ID is 643)

<img src="https://gyazo.com/8d25a43ee51668949d202c49fd9b645d.png" alt="penalty" width=1000 />


</a>

*** 
<a name="start">

### IV. Starting A Lesson 

If two or more counselors opened a slot for consultation, the counselor with the **HIGHEST ORDER** is prioritized. Other counselors can still open their slots on other AVAILABLE hours or days.  

**Controller Name:** `CounselorController` &nbsp; **Routes:** `admin/counselor-list`
<img src="https://gyazo.com/a39b671842e25c9bbaffe47fc2c37099.png" alt="startinglesson" width=1000 />

***

**Guideline During the Counseling Reservation:**

* It is possible to proceed to counseling ahead of reserved time as long as the counselor is online. But this only works for the student/s who already made reservations.  
* Counselors cannot send message while class is going on 
* There is **No Request for Lesson** in a Counseling Reservation  
* Both counselor and student can change the teaching material while the class is going on 
* When teaching material is changed to **Callan Method**, the content is replaced with the Level Check Test which requires **0 coins** <br />

**Controller Name:** `HomeController/chat` &nbsp; **Route:** `/chat` 

![full view of counseling](https://gyazo.com/1b17122d6cbfb386dc81e86831e053e6.png)

</a>

*** 

<a name="memberinfo">

### V. Member Information Menu (During Counseling Reservation)

A release reservation button is added which counselor can used once the student exits the class. 

**Member Information**

<img src="https://gyazo.com/d93abc621896ab755e633aa7f562353d.png" alt="memberinfo" width=1000 />

*** 

**Add Note**

There are two ways to ADD NOTE (**`Memo`** AND **`Level Check`**). Both can be used and will be added as notes at the top of the student page

1. **Memo** 

![memo only](https://gyazo.com/f71ebe6bfa0f4b289d4e67852b8cda9c.png)


2. **Level Check** 

![level check](https://gyazo.com/fc83389afdf20a93ee3a49c17101053d.png)
![level check2](https://gyazo.com/50327c6c577d9a9f1d88f65ef986825b.png)  

*** 

**Counseling Attended Flag**

> Description: Counselor or Admin can modify the Counseling Attended Flag

|Counseling Attended Flag|Remarks|
|:---:| :---:|
|ON | users consume 100 coins |
|OFF | users consume 0 coins |
|ON/ OFF| Counselor can decide to change the flag status if counseling is necessary |
|OFF| Member cancels the reservation |
|ON| Member cancellation status is Student Late Cancellation|
|-|Counseling Flag is updated when payment is successful on next charge date|
|OFF|Settlement of Re-subscription|

</a>

*** 

<a name="scenarios">

### VI. Possible Scenarios 

**1. LESSON FINISHED** 

Depending on the length of lesson, status for office based counselors can either be **`Automatic Standby`** or **`Lesson Preparation Time`** while home based counselors will automatically redirect to **`Not Standby`** after the lesson ends. 

* Automatic Standby - Current lesson is less than 5 minutes. Teacher status will aitomatically change to **`Standby`**. 

<img src="https://gyazo.com/ad0403be630405f82093fb60aef727c7.png" alt="autstandby" width=600 /><br />


* Lesson Preparation Time - Current lesson is more than 5 minutes or the lesson ends successfully. Teacher status will change to **`Other`**. 

![lesson preparation time](https://gyazo.com/2937cf0bc7c6381e1708519828582286.png)

***

**2. LESSON FAILED**

> **Force Disconnection**

<img src="https://gyazo.com/826a3260b868d4c278ed4b5471f59174.png" alt="lessonfailed" width=600 />

*** 

**3. STUDENT EXITS THE CLASS WHILE IT IS GOING ON**  

> Description: Student exits the class. Counselor can either continue waiting for the student until the time ends or Release Reservation to end the class. Once Release Reservation button is chosen, the lesson automatically ends and teacher goes to **`Not Standby`**.  

[![Release Reservation](https://i.gyazo.com/9bccdac0b9c57d62cc63469d49846c8e.gif)](https://gyazo.com/9bccdac0b9c57d62cc63469d49846c8e)

</a>

<br />

[Back to TOP](#top)


