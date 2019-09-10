```
AGENDA 
1. add anchor tags
2. continue with four and five 
3. review and revise 

```

***
<a name="top">

## LINKS 

1. [Overview](#overview)
1. [Home/ Office Based to Counselors](#counselors)
1. [Cancellation of Counseling Reservation](#cancel)
1. [Starting a Lesson](#start)
1. [Member's Info (During Reservation)](#memberinfo)
1. [Possible Scenarios](#scenarios)

</a>

***

## Counseling Reservation

### I. Overview   

* **Rules of Lesson Reservation** is applicable to counseling.   
* Booking fee is **Free Once a Month**. If reservation is done more than once within a month, fees would be **100 NCC/ reservation**. 
* **7-day Free Trial users** can also avail of the counseling reservation 
* There is **No Alternative Teacher** for counseling reservation 
* Counseling supports Four(4) consultations
* Default language is **Japanese** <br />

_Teacher's Page:_

![counselors full page view for office based](https://gyazo.com/d03ca4393ba7ff39c73e5d9f450b0b7c.png)  

</a>

***

### II. Home based/ Office Based Teachers to Counselors 

By changing the Counseling Flag from OFF to ON (regardless of tutor's category), teachers can become COUNSELORS. 

**Controller Name:** `InstructorManageController` &nbsp; **Routes:** `admin/instructor-manage`
<img src="https://gyazo.com/d1239ab4b7690809faf7c89b4ddc0d4b.png" alt="teachertocounselor" width=1000 />

***

For new counselors, their order is posted as **`Not Yet`**. They are automatically placed at the bottom of the list. If their Stealth Flag = ON, they will remain HIDDEN on the list. 

**Controller Name:** `CounselorController` &nbsp; **Routes:** `admin/counselor-list`
<img src="https://gyazo.com/8aca0fc02ff8301e6477bb09c484707e.png" alt="counselorlist" width=1000 />
<img src="https://gyazo.com/9aedf32b92768f8989a4e0d43d5f532c.png" alt="counselorlist" width=1000 />


*** 

### III. Cancellation of Counseling Reservation  

Since the rules of reservation is applied in counseling, lesson cancellation policies work the same too. (_Note:_ Home Based Teachers can cancel the reservation ahead of time while ONLY **`Teacher Auto Cancellation`** works for Office Based Teachers)

|Cancellation Type|Expected Result|
|:---:|:---:|
|Student Late Cancellation |Teacher receives notification email. Cancelled Time is CLOSED and DISABLED |
|Student's Cancellation(0-1), (1-12), (12-24) & (24-)|Teacher receives notification email. Cancelled TIME is still AVAILABLE until TIME expires|
|Admin Cancellation (0-1), (1-12), (12-24) and (24-)|Cancelled TIME is OFF |<br />


**Teacher Cancellation**

* Cancellation done by Teacher involve penalties. Penalties vary depending on the rank ID and the basic amount ID set by the Admin. 
* If both the teacher and the student fails to attend the lesson, the status would automatically be **`Teacher Auto Cancellation`**

_Example:_ (Teacher rank ID is 18 and Basic Amount ID is 643)

<img src="https://gyazo.com/8d25a43ee51668949d202c49fd9b645d.png" alt="penalty" width=1000 />


*** 

### IV. Starting A Lesson 

If two or more counselor teachers opened a slot for consultation, the teacher with the **Highest Order** is prioritized. Other counselors can still open their slots on other AVAILABLE hours or days.  

**Controller Name:** `CounselorController` &nbsp; **Routes:** `admin/counselor-list`
<img src="https://gyazo.com/a39b671842e25c9bbaffe47fc2c37099.png" alt="startinglesson" width=1000 />

***

**Overview During the Counseling Reservation:**

* It is possible to proceed to counseling ahead of reserved time as long as the counselor is online. But this only works for the student/s who already made reservations.  
* Teachers cannot send message while class is going on 
* There is **NO Request for Lesson** in a Counseling Reservation  
* Both teacher and student can change the teaching material while the class is going on 
* When teaching material is changed to Callan Method, the content is replaced with a level check test which requires **0 coins** <br />


**Controller Name:** `HomeController/chat` &nbsp; **Route:** `/chat` 

![full view of counseling](https://gyazo.com/1b17122d6cbfb386dc81e86831e053e6.png)

*** 
```

### VI. Possible Scenarios 

1. **Lesson Finished** 

#for OFFICE based 

- automatic standby and lesson preparation time 

#for HOME based 

 - teacher's status automatically change from Standby to Not Standby 

// once the lesson ends, some menus will refresh and become updated: reservation history, member information will add info about student, message count increments, lesson history, review (both textbook and evaluation review)

2. **Lesson Failed**

#force disconnection - teacher was disconnected from the class 

https://gyazo.com/826a3260b868d4c278ed4b5471f59174 


**

3. **Lesson Cancels**

student exits the class. counselor can either continue to wait or release the reservation to end the class. once student exits class and teacher chooses the release reservation button on member's info, the lesson ends and teacher automatically goes to Not Standby  

**

### V. Member's Info (During Counseling Reservation)

- student's profile -https://gyazo.com/d93abc621896ab755e633aa7f562353d 
- memo and level check - https://gyazo.com/7005900d7f844006f011dbe972e85e6d
- memo only - https://gyazo.com/f71ebe6bfa0f4b289d4e67852b8cda9c . after saving the memo, the memo will be posted at the top of the student info  
- level check only 1 - https://gyazo.com/fc83389afdf20a93ee3a49c17101053d
- level check only 2 - https://gyazo.com/50327c6c577d9a9f1d88f65ef986825b

#once the teacher added memo, the notes would be displayed at the top and would still be editable during and after a lesson  (https://gyazo.com/b5ab5f43a48570e25d7bf8135555b351) 

#counseling attended flag can also be found on admin side 

<br />

[Back to TOP](#top)
