
***

## LINKS 

**Student's Cancellation**    

• [Late Cancellation](#late-cancel) • [(0-1)](#studcancel-01) • [(1-12), (12-24) & (24-)](#studcancel-rest)

**Teacher's Cancellation**

• [Auto Cancellation](#auto-cancel) • [(0-1)](#teachercancel-01) • [(1-12), (12-24) & (24-)](#teachercancel-rest)

**Admin Cancellation**

• [(0-1)](#admincancel-01) • [(1-12), (12-24) & (24-)](#admincancel-rest) • [(NP)](#np) 

**Settlement's Cancellation**

• [(0-1)](#sett-01) • [(1-12), (12-24) & (24-)](#sett-rest)


*** 

## General Standards for Lesson Cancellation 

<br />

### STUDENT'S CANCELLATION 

<a name="late-cancel">

**Test Case:** `Student's Late Cancellation`

**Category:** Reservation Cancellation 

**Scenario:** Student booked a reservation. Teacher is on ''STANDBY but student fails to attend to the lesson. AUTO-CANCEL after six (6) mins passed.

|TYPE| MENU| SUB-MENU |EXPECTED RESULT| 
|:---:|:---:|:---:| :---:|
|Admin| Teacher's Work Status| - |cancelled time is still ON, but student's nickname is removed| 
|Admin|Reservation List| - |status is 'Student's Late Cancellation'| 
|Teacher| - | - |should receive a reservation cancellation email | 
|Teacher| Reservation | Reservation History|status is 'Student's Late Cancellation' | 
|Teacher| Schedule | - |cancelled time is CLOSED and disabled | 
|Student|-|-|should receive 5 minutes before the start of the booking lesson email|
|Student|-|-|should receive a notice of reservation lesson/ cancellation email|
|Student| Instructor's Detail| Instructor's Schedule| cancelled time is DISABLED|

</a>

**
<br />

<a name="studcancel-01">

**Test Case:** `Student's Cancellation(0-1)`

**Category:** Reservation Cancellation  &nbsp; **Sub-Category:** Student fails to pay monthly payment / Account is withdrawn

**Scenario:** Student booked a reservation. Reservation is cancelled within an hour after a lesson reservation. 

|TYPE| MENU| SUB-MENU |EXPECTED RESULT| 
|:---:|:---:|:---:| :---:|
|Admin|Reservation List|- | status is 'Student's Cancellation(0-1)'|
|Admin|Teacher's Work Status|-|cancelled time is still ON, but student's nickname is removed|
|Teacher |Reservation| Reservation History| status is 'Student's Cancellation'|
|Teacher| Schedule |-| cancelled time is still AVAILABLE |
|Teacher|-|-| should receive a reservation cancellation email|
|Student|-|-|should receive a notice of reserved lesson cancellation|
|Student| Instructor's Detail| Instructor's Schedule| cancelled time is still AVAILABLE and student can reserve again|
|Student|Coin| | (x) reserved coin|


</a>


**
<br />

<a name="studcancel-rest">

**Test Case:** `Student's Cancellation(1-12), (12-24) & (24-)`

**Category:** Reservation Cancellation  &nbsp; **Sub-Category:** Student fails to pay monthly payment / Account is withdrawn

**Scenario:** Student booked a reservation. Reservation is cancelled one (1) hour onwards after a lesson reservation.  

|TYPE| MENU| SUB-MENU |EXPECTED RESULT| 
|:---:|:---:|:---:| :---:|
|Admin|Teacher's Work Status|-|cancelled time is still ON, but student's nickname is removed|
|Admin|Reservation List|-|status is 'Student's Cancellation(1-12), (12-24) or (24-)'|
|Teacher|Reservation| Reservation History|status is 'Student's Cancellation(1-12), (12-24) or (24-)'|
|Teacher|-|-| should receive a reservation cancellation email|
|Teacher| Schedule |-| cancelled time is still AVAILABLE |
|Student|-|-|should receive a notice of reserved lesson cancellation|
|Student| Instructor's Detail| Instructor's Schedule| cancelled time is still AVAILABLE and student can reserve again|
|Student|Coin|-| (x) cancellation fee|
|Student|Coin|-| (√) coin spent | 

</a>


Teacher	Reservation History status is 'Student's Cancellation (1-12), (12-24) and (24-)' 
	should accept mail for cancellation
	cancelled time is still AVAILABLE on schedule
Student	should receive a 'notice of reserved lesson cancellation
	On Instructor's schedule, cancelled time will still be AVAILALE and student can reserve again
	(x) cancellation fee
	(√) coin return

<br />

***
***

<br />

### TEACHER'S CANCELLATION

<a name="auto-cancel">

**Test Case:** `Teacher's Auto Cancellation`

**Category:** Reservation Cancellation  

**Scenario:** Student booked a reservation. Teacher is either Offline or Not Standby although student is ONLINE. AUTO-CANCEL during the reservation time.


|TYPE| MENU| SUB-MENU |EXPECTED RESULT| 
|:---:|:---:|:---:| :---:|
|Admin|Teacher's Work Status|-|cancelled time is OFF and student's nickname is removed|
|Admin|Reservation List|-|status is 'Teacher's Auto Cancellation'|
|Teacher|Reservation| Reservation History|status is 'Teacher's Auto Cancellation'|
|Teacher| Schedule |-| cancelled time is CLOSED |
|Student|-|-| should receive a reservation cancellation email|
|Student| Instructor's Detail| Instructor's Schedule| cancelled time is DISABLED |
|Student|-|-|should receive a notice of reserved lesson cancellation|
|Student|Coin|-|(√) apology coin|
|Student|Coin|-|(√) reservation coin|

</a>
<br />
***
<br />

<a name="teachercancel-01">

**Test Case:** `Teacher's Cancellation(0-1)`

**Category:** Reservation Cancellation  

*Action:* Cancel button is 

**Scenario:** Student booked a reservation. Teacher cancels within an hour after a lesson reservation.  

|TYPE| MENU| SUB-MENU |EXPECTED RESULT| 
|:---:|:---:|:---:| :---:|
|Admin|Teacher's Work Status|-|cancelled time is OFF and student's nickname is removed|
|Admin|Reservation List|-|status is 'Teacher's Cancellation(0-1)'|
|Teacher|Reservation| Reservation History|status is 'Teacher's Cancellation(0-1)'|
|Teacher| Schedule |-| cancelled time is OFF |
|Teacher|- |-|-60NCC / slot (penalty coin)|
|Teacher|-|-|should receive a Cancel Reservation dialog box|
|Student| Instructor's Detail| Instructor's Schedule| cancelled time is REMOVED |
|Student|-|-|should receive a notice of reserved lesson cancellation|
|Student|-|-| should receive a reservation cancellation email|
|Student|Coin|-|(√) apology coin|
|Student|Coin|-|(√) reservation coin|

</a>

***
<br />

**Test Case:** `Teacher's Cancellation(1-12), (12-24) and (24-)`

**Category:** Reservation Cancellation  

**Scenario:** Student booked a reservation. Teacher cancels the reservation one(1) hour onwards after a lesson reservation.

|TYPE| MENU| SUB-MENU |EXPECTED RESULT| 
|:---:|:---:|:---:| :---:|
|Admin|Teacher's Work Status|-|cancelled time is OFF and student's nickname is removed|
|Admin|Reservation List|-|status is 'Teacher's Cancellation(1-12), (12-24), or (24-)'|
|Teacher| Schedule |-| cancelled time is OFF |
|Teacher|-|-|-20NCC / slot(penalty coin)|
|Teacher|Reservation| Reservation History|status is 'Teacher's Cancellation(1-12), (12-24), or (24-)'|
|Teacher|-|-|should receive a Cancel Reservation dialog box|
|Student| Instructor's Detail| Instructor's Schedule| cancelled time is REMOVED |
|Student|-|-|should receive a notice of reserved lesson cancellation|
|Student|-|-| should receive a reservation cancellation email|
|Student|Coin|-|(√) apology coin|
|Student|Coin|-|(√) reservation coin|










