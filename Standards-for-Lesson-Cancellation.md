
***

## LINKS 


*** 


## General Standards for Lesson Cancellation 

<br />

**Test Case:** `Admin Cancellation(0-1)`

**Scenario:** A student booked a reservation. Admin cancels the reservation within an hour after reservation is made.

**Action:** Cancel a Reservation button is clicked 

| TYPE | OUTPUT |
|:---:|:---:| 
|Admin| Teacher Work Status is OFF & Student's name and picture is removed|
|Admin |Reservation List status is 'Admin Cancellation(0-1)' |
|Teacher| Scheduled timeslot is OFF |
|Teacher|Reservation History status is 'Admin Cancellation(0-1)'|
|Student| Should receive a 'Notice of reservation lesson cancellation'|
|Student| Should receive an email of cancelled lesson |
|Student| Booking lesson fee (√) refund |
|Student| Used coin (√) refund|
|Student|On Instructor's profle, the cancelled timeslot is removed from the instructor's schedule|

***
<br />


**Test Case:** `Admin Cancellation (1-12), (12-24) and (24-)`

**Category/ Sub-Category:** Reservation Cancellation 

**Scenario:** Student book a reservation. Then, the Teacher Work Status is turned OFF by the Admin one hour onward after the reservation 


