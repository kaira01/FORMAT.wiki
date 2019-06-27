
***

## LINKS 

[Student's Late Cancellation](#stud-late-cancel)

[Student's Cancellation(0-1)](#stud-cancel-01)

[Student's Cancellation(1-12), Student's Cancellation(12-24) and  Student's Cancellation(24-)](#stud-cancel-rest)



***


## General Standards for Lesson Cancellation

<br />

<a name="stud-late-cancel">

**Test Case:** `Student's Late Cancellation`

**Category/ Sub-Category:** Reservation Cancellation

**Definition:** Student made a reservation. Teacher is on 'Standby' but student fails to attend. AUTO-CANCEL occurs when more than six(6) minutes passed. 

| Type | Area/s Involved |Expected Result/s |
|:---:|:---:| :---:| 
|Admin | Reservation List | reflects a 'Student's Late Cancellation' status| 
|Admin Teacher|Work Status | button stays RED and name changes to OFF| 
|Lecturer | Scheduled Time | cancelled time changes to GRAY |
|Lecturer |Reservation history | reflects 'Student's Late Cancellation' status |
|Lecturer | | should accept a cancellation email |
|Student|Number of Coins| (√) refund |

</a>

<br />

<a name="stud-cancel-01">

**Test Case:** `Student's Cancellation(0-1)`

**Category/ Sub-Category:** Student fails to pay monthly payment or account is withdrawn. 

**Definition:** Cancellation period is less than an hour. Redirect to the teacher's waiting detail. 

| Type | Area/s Involved |Expected Result/s |
|:---:|:---:| :---:| 
|Admin | Reservation List | reflects a 'Student's Cancellation(0-1)' status| 
|Lecturer |Reservation history | reflects 'Student's Late Cancellation(0-1)' status |
|Lecturer | | should accept a cancellation email |
|Student|Number of Coins| (√) refund |
|Student|Reservation Coins| (x) refund |

</a>

<br />

<a name="stud-cancel-rest">

**Test Case:** `Student's Cancellation(1-12), Student's Cancellation(12-24) and  Student's Cancellation(24-)`

**Category/ Sub-Category:** Reservation Cancellation/ Student fails to pay monthly payment or account is withdrawn. 

**Definition:**  Student made a reservation. Reservation is cancelled more than hour. 

| Type | Area/s Involved |Expected Result/s |
|:---:|:---:| :---:| 
|Admin | Reservation List | reflects a 'Student's Cancellation(1-12), Student's Cancellation(12-24) or Student's Cancellation(24-)' status _(Note: Check Coin History)_ | 
|Admin Teacher|Work Status | button stays RED and name changes to OFF| 
|Lecturer |Reservation history | reflects 'Student's Cancellation(1-12), Student's Cancellation(12-24) or Student's Cancellation(24-)' status |
|Lecturer | Scheduled Time | cancelled time must be 'AVAILABLE' |
|Lecturer | | should accept a cancellation email |
|Student| Spent Coins| (√) refund |

</a>

***

