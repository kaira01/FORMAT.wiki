// process works the same with lesson reservation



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

### 1.1 Before Lesson Starts
 
Homebased teacher opens a schedule. Once student made a reservation, the following menus will be updated: 

1.  On **_Schedule_**, student's image and nickname is added with the word reserved and a cancel button 
1.  On **_Reservation list_**, count of lesson plus the lesson information is added  
1.  On **_Student's Info_**, the information of student/s who booked a reservation is added 

<br />

Teacher will be notified with this display modal:  

<img src="https://gyazo.com/18c2fd98eda0b030f10f8382e62792dd.png" alt="notice" width=590 height=400 />
<img src="https://gyazo.com/e0eff219d7c5eadeefa8243ad188db24.png" alt="notice" width=590 height=400 />

*** 

### 1.2 During the Lesson  

**Lesson and Textbook Guidelines**

1. Teachers are requested for device permissions (camera and microphone settings). Request for lessons will also appear if there are any.  
1. Teacher can still change the teaching materials _EXCEPT_ Callan Method, Callan Business, Callan Kids, Eiken and Counseling unless its a Callan Reservation.  
1. During a Callan Lesson, the teacher cannot change the teaching materials. 
1. Teachers can ONLY send a message after the lesson. 

<br />

**Controller Name:** `HomeController/chat` &nbsp; **Routes:** `/chat`

![lesson start](https://gyazo.com/a6c7c83f72b05b0066eeb22b8604f3fd.png)

***

### 1.3 After a Lesson

Once the lesson ends, updates will reflect on the following menus: 

1. **_Message_** count increments by 1 
1. **_Reservation History_** displays the detail of the reserved class, including its status 
1. **_Textbooks and Review evaluation_** rating changes  
1. **_Teaching history_** displays the history of lesson, including the Lesson Type

***

### 1.4 Possible Scenarios: 

**SCENARIO I.** Lesson Finished

* Homebased Teacher can now send lesson message to the student
* Homebased Teacher status AUTOMATICALLY goes from STANDBY to NOT STANDBY 

*** 

**SCENARIO II.** Lesson Failed

**Force Disconnection:**
 
<img src="https://gyazo.com/45c2b289bffbb49a92f9dbe8edce68f6.png" alt="forcedisconnection" width=500 />

***

**SCENARIO III.** Student Exits Class 

* Student exits the class while it is going on. If the student does not return within the reservation time range, the system will automatically end the lesson.

***

### 1.5 Lesson Cancellation Process 

|Cancellation Type|Expected Result|
|:---:|:---:|
|Student Late Cancellation|Teacher is receives notification email. Cancelled TIME is Closed and Disabled |
|Student's Cancellation(0-1), (1-12), (12-24) & (24-)|Teacher receives notification email. Cancelled TIME is still Available until TIME expires|
|Admin Cancellation (0-1), (1-12), (12-24) and (24-)|Cancelled TIME is OFF |<br />


**Teacher Cancellation**

* Cancellation done by Teacher involve penalties. Penalties vary depending on the rank coin ID and the amount set by the Admin. 
* If both the teacher and the student fails to attend the lesson, the status would automatically be **`Teacher Auto Cancellation`**

**Controller Name:** `HBTeacherPayrollController/basicAmount` &nbsp; **Routes:** `/home-based`

_Example:_ (Teacher rank coin ID is 13)

<img src="https://gyazo.com/159ef7b41461dd99eab30f8fb283fff6.png" alt="penalty" width=1000 />

</a>

***
***  

<a name="officebase">

## 2. Reservation Lesson for Office Based Teachers 

_Special Case Scenario:_ Office based teachers cannot change schedules when its breaktime.

![screenshot](https://gyazo.com/3aa2a84e65fd0bb2ace12830eef112f7.png)

*** 

### 2.1 Before Lesson Starts 

Office based teacher opens a schedule. Once student made a reservation, the following menus will be updated: 

1.  On **_Schedule_**, student's image and nickname is added with the word reserved  
1.  On **_Reservation list_**, count of lesson plus the lesson information is added  
1.  On **_Student's Info_**, the information of student/s who booked a reservation is added

*** 

### 2.2 During the Lesson 

**Lesson and Textbook Guidelines**

1. Office based teachers can change their slot status from available to meal break. Slots with meal break status won't be visible on the student side.
1. Before the lesson starts, teachers are requested for device permissions (camera and microphone settings). Request for lessons will also appear if there are any.   
1. Teacher can still change the teaching materials _EXCEPT_ Callan Method, Callan Business, Callan Kids, Eiken and Counseling unless its a Callan Reservation.  
1. During a Callan Lesson, the teacher cannot change the teaching materials. 
1. Teachers can ONLY send a message after the lesson. <br />

**Controller Name:** `HomeController/chat` &nbsp; **Routes:** `/chat`

![`FULL PAGE SCREENSHOT`](https://gyazo.com/1c871b3530b2a3798f628cd87deb2241.png)

*** 

### 2.3 After a Lesson  

Once the lesson ends, updates will reflect on the following menus: 

1. **_Message_** count increments by 1 
1. **_Reservation History_** displays the detail of the reserved class, including its status 
1. **_Textbooks and Review evaluation_** rating changes  
1. **_Teaching history_** displays the history of lesson, including the Lesson Type

*** 

### 2.4 Possible Scenarios

**SCENARIO I.** Lesson Finished 

* Office based teacher status varies: 

1. Automatic Standby - Current lesson is less than 5 minutes. Teacher status will aitomatically change to **`Standby`**. 

<img src="https://gyazo.com/ad0403be630405f82093fb60aef727c7.png" alt="autstandby" width=600 />

*** 

2. Lesson Preparation Time - Current lesson is more than 5 minutes. Teacher status will change to **`Other`**. 

![lesson preparation time](https://gyazo.com/2937cf0bc7c6381e1708519828582286.png)

***

**SCENARIO II** Lesson Failed 

**Force Disconnection:**
 
<img src="https://gyazo.com/45c2b289bffbb49a92f9dbe8edce68f6.png" alt="forcedisconnection" width=600 />

***

**SCENARIO III.** Student Exits the Class

* Student exits the class while going on. If the student does not return within the reservation time range, the system will automatically end the lesson.

*** 

### 2.5 Lesson Cancellation Process 

**`Teacher Auto Cancellation`** is the ONLY cancellation possible for office based teachers since they can't cancel a reservation. 

</a>

[Back to TOP](#top)

