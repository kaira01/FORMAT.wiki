
***

<a name="top">

## LINKS 

1. [Reservation Lesson for Homebased Teachers](#homebase)
1. [Reservation Lesson for Office Based Teachers](#officebase)

</a>

***

<a name="homebase">

## 1. Reservation Lesson for Homebased Teachers 

_Special Case Scenario:_ Homebased Teachers need to open a slot first before they can go on Standby Mode. 

![`screenshot`](https://gyazo.com/a09818fb13f50e43d068d5d8e191b19c.png)

*** 

### Student Reserves Lesson 
 
Once a student reserves a lesson, a teacher will be notified and this display modal appears on teacher screen. Updates will apply on other menus too: 

* On Reservation list, count of reservation lesson is added 
* On Student's Info, the information of student/s who booked a reservation is added 

<img src="https://gyazo.com/18c2fd98eda0b030f10f8382e62792dd.png" alt="notice" width=590 height=400 />
<img src="https://gyazo.com/e0eff219d7c5eadeefa8243ad188db24.png" alt="notice" width=590 height=400 />

***

### Lesson Cancellation 

* Cancellation done by Student or Admin notifies the teacher through email. 
* Cancellation done by Teacher involve penalties. Penalties vary depending on the rank coin ID and the amount set by the Admin. <br />

_Example:_

**Controller Name:** `HBTeacherPayrollController/basicAmount` &nbsp; **Routes:** `/home-based`

<img src="https://gyazo.com/159ef7b41461dd99eab30f8fb283fff6.png" alt="penalty" width=1000 />

***  

### Lesson and Textbook Guidelines

* Before the lesson starts, teachers are requested for device permissions (camera and microphone settings). Request for lessons will also appear if there are any.  
* Teacher can still change the teaching materials _EXCEPT_ Callan Method, Callan Business, Callan Kids, Eiken and Counseling unless its a Callan Reservation.  
* During a Callan Lesson, the teacher cannot change the teaching materials. 
* Teachers can ONLY send a message after the lesson. 

<br />

**Controller Name:** `HomeController/chat` &nbsp; **Routes:** `/chat`

![lesson start](https://gyazo.com/a6c7c83f72b05b0066eeb22b8604f3fd.png)

*** 

### Possible Scenarios

**SCENARIO I.** Lesson Finish

* On teacher's page, the message, lesson review, history and reservation history menus will be updated. 
* Homebased Teacher can now send lesson message to the student
* Homebased Teacher status AUTOMATICALLY goes from STANDBY to NOT STANDBY 

*** 

**SCENARIO II.** Lesson Fail

**Force Disconnection:**
 
<img src="https://gyazo.com/45c2b289bffbb49a92f9dbe8edce68f6.png" alt="forcedisconnection" width=500 />

***

**SCENARIO III.** Lesson Cancel 

* Student exits the class while going on. If the student does not return within the reservation time range, the system will automatically end the lesson.

</a>

***

<a name="officebase">

## 2. Reservation Lesson for Office Based Teachers 

_Special Case Scenario:_ Office based teachers can open lesson slots _EXCEPT_ during breaktime.

![screenshot](https://gyazo.com/3aa2a84e65fd0bb2ace12830eef112f7.png)

*** 
### Lesson Cancellation 

There is no teacher cancellation for Office Based Teachers except `Teacher's Auto Cancellation`


### Lesson and Textbook Guidelines

 
* Before the lesson starts, teachers are requested for device permissions (camera and microphone settings). Request for lessons will also appear if there are any.   
* Teacher can still change the teaching materials _EXCEPT_ Callan Method, Callan Business, Callan Kids, Eiken and Counseling unless its a Callan Reservation.  
* During a Callan Lesson, the teacher cannot change the teaching materials. 
* Teachers can ONLY send a message after the lesson. 

![`FULL PAGE SCREENSHOT`](https://gyazo.com/1c871b3530b2a3798f628cd87deb2241.png)

*** 

_Break Limit:_

Break limit depends on the number of limits that the ADMIN sets. 

* Office based teachers can change their slot status from available to meal break. Slots with meal break status won't be visible on the student side.

**Controller Name:** `InstructorBreakLimitController` &nbsp; **Routes:** `/break-limit/*`

![break limit](https://gyazo.com/b8a219bb95cd7db63349663581d47966.png)

***

### Possible Scenarios

**SCENARIO I.** Lesson Finish 

* Automatic Standby - Current lesson is less than 5 minutes. Teacher status will aitomatically change to **`Standby`**. 

<img src="https://gyazo.com/ad0403be630405f82093fb60aef727c7.png" alt="autstandby" width=600 /><br />

* Lesson Preparation Time - Current lesson is more than 5 minutes. Teacher status will change to **`Other`**. 

![lesson preparation time](https://gyazo.com/2937cf0bc7c6381e1708519828582286.png)

***

**SCENARIO II** Lesson Fail 

**Force Disconnection:**
 
<img src="https://gyazo.com/45c2b289bffbb49a92f9dbe8edce68f6.png" alt="forcedisconnection" width=600 />

***

**SCENARIO III.** Lesson Cancel

* Student exits the class while going on. If the student does not return within the reservation time range, the system will automatically end the lesson.

</a>

[Back to TOP](#top)

*** 
