
***

## LINKS 


*** 


## General Standards for Lesson Cancellation 

<br />

**Test Case:** `Student's Late Cancellation`

**Category:** Reservation Cancellation 

**Scenario:** Student booked a reservation. Teacher is on ''STANDBY but student fails to attend to the lesson. AUTO-CANCEL after six (6) mins passed.

|TYPE| MENU| OUTPUT| 
|:---:|:---:|:---:|
|Admin| Teacher's Work Status| cancelled timeslot is OFF | 
|Admin|Reservation List| status is 'Student's Late Cancellation'| 
|Teacher|| should receive Reservation cancellation email | 
|Teacher| Reservation History | status is 'Student's Late Cancellation' | 
|Student|Coin | (√) Coin Return  |


***
<br />

**Test Case:** `Student's Cancellation(0-1)`

**Category:** Reservation Cancellation  &nbsp; **Sub-Category:** Student fails to pay monthly payment / Account is withdrawn

**Scenario:** Student booked a reservation. Reservation is cancelled within an hour

