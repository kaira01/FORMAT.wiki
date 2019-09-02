***
```
During counseling ! 

* full page view > https://gyazo.com/c9f056d37cb0e1e4ac80e8db39fb98e1.png 
* reservation form > https://gyazo.com/69c8804e79af970969a7cb9cf5745231.png 

***

LETS MAKE THIS STEP BY STEP (my own guide only)

FOR OFFICE BASED TEACHERS!
1. Student booked a lesson. office based teachers can go to standby mode without opening a slot. teacher's menus will be updated
2. Except for callan, toeic and counseling, teachers and students can still change the teaching materials 
3. lesson cancellation happens (apply student and admin only)
4. start of class (lesson finish, lesson fail, lesson cancel) //try to add guidelines if possible 
5. REMINDER: consider the changes of lamp color since office based teachers have different work status 
6. guidelines
7. lesson start 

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

**Textbook Guidelines**

* Teacher can still change the teaching materials _EXCEPT_ Callan Method, Callan Business, Callan Kids, Eiken and Counseling 
* During a Callan Lesson, the teacher cannot change the teaching materials 

<br />

**Controller Name:** `HomeController/chat` &nbsp; **Routes:** `/chat`

![lesson start](https://gyazo.com/a6c7c83f72b05b0066eeb22b8604f3fd.png)

*** 

**Possible Scenarios:** 

1. **Lesson Finish** - Lesson is completed and time is properly consumed. 

* On teacher's page, UPDATED MENUS are message, lesson review, history and reservation history. 
* Homebased Teacher can now send lesson message to the student
* Homebased Teacher status AUTOMATICALLY goes from STANDBY to NOT STANDBY 

*** 

2. **Lesson Fail** - Errors or issues happen while the class is going on. 

**Force Disconnection:**
 
<img src="https://gyazo.com/45c2b289bffbb49a92f9dbe8edce68f6.png" alt="forcedisconnection" width=500 />

***

3. **Lesson Cancel** - Student exits the class while going on. If the student does not return within the reservation time range, the system will automatically end the lesson.


***


## Reservation Lesson for Office Based Teachers 

* For Office based teachers, teacher can go to Standby, Other, break or meal break anytime (*conditions apply for some status*)
* Office based teachers cannot cancel a reservation 

[`FULL PAGE SCREENSHOT`](https://gyazo.com/1c871b3530b2a3798f628cd87deb2241)

***

1. LESSON FINISH 
description: once lesson finish. office based teachers status will change depending on circumstances:  

* lesson preparation time . https://gyazo.com* /2937cf0bc7c6381e1708519828582286
* automatic standby > https://gyazo.com/ad0403be630405f82093fb60aef727c7 
* schedules can't be changed during breaktime https://gyazo.com/3aa2a84e65fd0bb2ace12830eef112f7.png (teacher tries to change the schedule from available to meal break during breaktime)
* forcefully disconnected from the lesson > https://gyazo.com/45c2b289bffbb49a92f9dbe8edce68f6.png 
* break limits > check admin 

2. STUDENT EXITS THE CLASS 
 description: student exits class while it is going on 

3. LESSON FAIL 
  description: disconnection notice, system error or network error  


*** 

3. For teachers whose counseling flag is ON 

```