```

GUIDELINES: 
* once callan is chosen, teacher cannot change the contents of the teaching materials 
* access cam and microphone > https://gyazo.com/449e8101126f76223d0656981f5be9b6 
* reserved lesson was cancelled by student (student cancellation 0-1) https://gyazo.com/b6dc6515a14eb1a530732c79a7c93444
* student has request for lesson > https://gyazo.com/8515cc9c102abee7f8022c3a471f852c 
* make sure to have a CALLAN lesson after normal lessons 
* lesson preparation time . https://gyazo.com/2937cf0bc7c6381e1708519828582286
* automatic standby > https://gyazo.com/ad0403be630405f82093fb60aef727c7 
* schedules can't be changed during breaktime https://gyazo.com/3aa2a84e65fd0bb2ace12830eef112f7.png (teacher tries to change the schedule from available to meal break during breaktime)
* forcefully disconnected from the lesson > https://gyazo.com/45c2b289bffbb49a92f9dbe8edce68f6.png 
* break limit > check admin 
* recommended native and Japanese teachers 
* popular teacher campaign (refer to student's page)

> refer here for the payment, fees and penalties https://english.fdc-inc.com/teacher/guide/payment/fee 

***

During counseling ! 

full page view > https://gyazo.com/c9f056d37cb0e1e4ac80e8db39fb98e1.png 
reservation form > https://gyazo.com/69c8804e79af970969a7cb9cf5745231.png 

```

## 1. Reservation Lesson for Homebased Teachers 

**Fees:**

**Controller Name:** `GuideController/page` &nbsp; **Routes:** `/teacher/guide/payment/fee`

![fees](https://gyazo.com/7d2418f52e53f5d278b8fc1cd09f5a11.png)

***


**Notice:**

Once a student booked a lesson, Homebased Teachers are notified and a display modal will show up: 

<img src="https://gyazo.com/18c2fd98eda0b030f10f8382e62792dd.png" alt="reserved" width=500 />

<img src="https://gyazo.com/e0eff219d7c5eadeefa8243ad188db24.png" alt="reserved" width=500 />

***

### Cancellation Scenarios: 

**Scenario 1**: Student Cancellation (**`Late Cancellation`**,**` (0-1), (1-12), (12-24) & (24-)`**)

When a student cancels a reserved lesson, the teacher is notified. Cancelled slots remain AVAILABLE until the time expires.  

*** 

Scenario 2: Teacher Cancellation (auto cancellation, 0-1, 1-12, 12-24, and 24-)

Teacher cancels the reservation. Penalties are included.

* For teacher cancellation (0-1), penalty coins are -60 NCC 
* For teacher cancellation (1-12), (12-24) & (24-), penalty coins are -20 NCC 

*** 

Scenario 3: Admin Cancellation 

Admin cancellation happens. teacher receives an email notification regarding the cancellation. 

*** 

* student late cancellation . teacher is notified via email regarding the cancellation of students. if there is enough time, the reserved slot remains OPEN 
* teacher auto cancellation - penalties included. students would receive apology + coin return. cancelled time is off. 


***

1. teacher opens a slot. student reserved a lesson. 
2. teacher is notified every time a student booked a lesson via email and reservation list. lesson information is added on the reservation list  
3. any student or admin cancellation allows the teacher to receive an email alert (refer to CANCELLATION BY TEACHER, ADMIN AND STUDENT)
4. WHEN CLASS IS NEAR: 
> IF STANDBY, the lamp color turns to yellow 
> IF NOT STANDBY, the lamp color turns to orange 


DURING

1. screenshots 
2. controller and routes
3. possible error conditions: disconnection, exit/ cancel, fail 
4. lesson finish/ lesson fail 
5. cannot send message while the class is going on 


AFTER
1. check the possible affected menus

AFFECTED MENUS ON A RESERVED LESSON: 
message 
history
lesson review 
payment and payslip 
schedule 
reservation 



*** 

!!HOMEBASED TEACHERS!!

1. BEFORE LESSON STARTS

* student booked a lesson popup (HB) > https://gyazo.com/18c2fd98eda0b030f10f8382e62792dd & https://gyazo.com/e0eff219d7c5eadeefa8243ad188db24
* reservation cancel (teacher did not go to standby 10 mins prior to the start of the class) > 
* reservation proceeds > start of class 
* teacher decides to cancel a reservation  > https://gyazo.com/cd2ef3ddba013e6f2d14abd342c7d67a.png 
* teacher cancellation is subject to penalties > refer to this https://english.fdc-inc.com/teacher/guide/payment/fee 
* student, admin and teacher cancellation > refer to guidelines 

2. DURING 

possible scenarios: 
- student exits the class
- student closes the window or tab 
- messages cannot be sent during lesson but student-teacher can still communicate through chat 
- some menus might be hidden 
- lessons can be fail, finish or cancel 

> screenshots
- request for lesson https://gyazo.com/bef146cc56392c86f35f53c221f2ed54
- full page view https://gyazo.com/a6c7c83f72b05b0066eeb22b8604f3fd   


```
- student can exit the class and enter again 
- complete/ finish 
- fail 

```

## Reserved Lesson for Office Based Teachers 

//there is no cancellation of lessons for office based teachers. this feature only woks for 


https://gyazo.com/1c871b3530b2a3798f628cd87deb2241 - full page screenshot 