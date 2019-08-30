***
```
GUIDELINES: 
* once callan is chosen, teacher cannot change the contents of the teaching materials 
* make sure to have a CALLAN lesson after normal lessons 
* does campaigns and recommendations affect the payment of the teachers? 
* refer here for the payment, fees and penalties https://english.fdc-inc.com/teacher/guide/payment/fee 

During counseling ! 

* full page view > https://gyazo.com/c9f056d37cb0e1e4ac80e8db39fb98e1.png 
* reservation form > https://gyazo.com/69c8804e79af970969a7cb9cf5745231.png 

LETS MAKE THIS STEP BY STEP (my own guide only)

FOR HOMEBASED TEACHERS!
// 1. Teacher needs to open a slot before going STANDBY (display modal appears if the teacher does not open slots) 
//2. Student reserves a slot. teacher is notified. reservation list count is reflected on teacher page. students name is reflected on student info 
// 3. change of lamp color (depending on the current status of HB teacher)
//4. Student Cancellation (0-1, 1-12, 12-24 and 24-), Teacher Cancellation (0-1, 1-12, 12-24 and 24-), Admin Cancellation (0-1, 1-12, 12-24 and 24-) 
//5. Cancellation SCENARIOS: 
  - Lesson starts. Student late cancellation 
  - Lesson starts. Teacher auto cancellation 
  - Lesson starts. Both teacher and student did not attend (teacher auto cancellation) 
//6. During a Lesson 
   - teacher can change the teaching materials except callan 
   - during callan lessons, the teaching materials can't be change
   - cannot send message while the class is going on 
   - notes made by teachers and other teachers 
//6.1. Lesson Finish
   - lesson is completed 
   - on teacher menu, updated menus are message, lesson review, history, reservation history 
   - teacher can now send a message to the student 
   - teacher status automatically goes from standby to not standby 
6.2. Lesson Fail  
   - system errors, FORCE disconnection, network errors, unexpected problems 
   - what will happen on teacher side if these occur? 
6.3 Student exits class while it is going on 

  
```
***

## 1. Reservation Lesson for Homebased Teachers 

**Special Case Scenario:** Homebased Teachers need to open a slot first before they can go on Standby Mode. 

![`screenshot`](https://gyazo.com/a09818fb13f50e43d068d5d8e191b19c.png)

*** 

### 1.1 Student Reserves a Lesson  
 
Once a student reserves a lesson, a teacher will be notified and this display modal appears on teacher screen. Updates will apply on other menus: 

* On Reservation list, count of reservation lesson is added 
* On Student's Info, the information of student/s who booked a reservation is added 

<img src="https://gyazo.com/18c2fd98eda0b030f10f8382e62792dd.png" alt="notice" width=590 height=400 />
<img src="https://gyazo.com/e0eff219d7c5eadeefa8243ad188db24.png" alt="notice" width=590 height=400 />

***  

### 1.2 Cancellation Scenarios 

Since this is a reserved lesson, student, admin or teacher cancellation can occur before the lesson starts. (_Note:_ This applies to all cancellation types)

* Cancellation done by Student or Admin notifies the teacher through email. 
* Cancellation done by Teacher involve penalties. Penalties vary depending on the amount set by the Admin. 

***

### 1.3 Lesson Starts

**Teacher Work Status**

* IF teacher is on STANDBY 5 minutes before the reserved time, lamp color changes from BLUE to YELLOW 
* IF teacher is NOT STANDBY 5 minutes before the reserved time, lamp color changes from GRAY to ORANGE

<br />

**Lesson Guidelines**

* Teacher can still change the teaching materials _EXCEPT_ Callan, Counseling  
* During a Callan Lesson, teacher cannot change the teaching materials 
* Teacher cannot send lesson message to the student while the class is going on 
* Notes sent from other teachers can be reviewed and reserved teacher can also create and share notes 

<br />

**Controller Name:** `HomeController/chat` &nbsp; **Routes:** `/chat`

![lesson start](https://gyazo.com/a6c7c83f72b05b0066eeb22b8604f3fd.png)

*** 

**Possible Scenarios:** While the class is going on, there are three possible scenarios that might happen: 

1. LESSON FINISH - Lesson is completed and time is properly consumed. 

* On teacher's page, UPDATED MENUS are message, lesson review, history and reservation history. 
* Homebased Teacher can now send lesson message to the student
* Homebased Teacher status AUTOMATICALLY goes from STANDBY to NOT STANDBY 

*** 

1. LESSON FAIL - Errors or issues happen while the class is going on. 

**Force Disconnection:**
 
<img src="https://gyazo.com/45c2b289bffbb49a92f9dbe8edce68f6.png" alt="forcedisconnection" width=500 />

***

1. LESSON CANCEL - Student exits the class while going on. 

```
```

## Reserved Lesson for Office Based Teachers 

* For Office based teachers, teacher can go to Standby, Other, break or meal break anytime (*conditions apply for some status*)
* Office based teachers cannot cancel a reservation 

[`FULL PAGE SCREENSHOT`](https://gyazo.com/1c871b3530b2a3798f628cd87deb2241)

***

1. LESSON FINISH 
description: once lesson finish. office based teachers status will change depending on circumstances:  

* lesson preparation time . https://gyazo.com/2937cf0bc7c6381e1708519828582286
* automatic standby > https://gyazo.com/ad0403be630405f82093fb60aef727c7 
* schedules can't be changed during breaktime https://gyazo.com/3aa2a84e65fd0bb2ace12830eef112f7.png (teacher tries to change the schedule from available to meal break during breaktime)
* forcefully disconnected from the lesson > https://gyazo.com/45c2b289bffbb49a92f9dbe8edce68f6.png 
* break limit > check admin 

2. STUDENT EXITS THE CLASS 
 description: student exits class while it is going on 

3. LESSON FAIL 
  description: disconnection notice, system error or network error  


*** 

3. For teachers whose counseling flag is ON 

```