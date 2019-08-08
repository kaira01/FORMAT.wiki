*** 

## LINKS 

1. [Reservation List](#reservationlist)

**CATEGORIES:** 
1. [Under Reservation](#underreservation)
1. [Lesson Completed](#lessoncompleted)
1. [Cancel Already](#cancel)
1. [All](#all)

*** 

## Reservation List 

Pagination: **`20`**

Sorting Condition: **`DESCENDING ORDER based on Lesson Date and Time`**

**Controller Name:** `LessonReservationController` &nbsp; **Routes:** `/lesson-reservation`

**1.1 Not Empty**

> [screenshot](https://gyazo.com/36d58e85bffd5eb48b1fe79cdcc3726d.png)

***

**1.2 Empty** 

![reservation list](https://gyazo.com/ef3cf66050b0f1c1a56a30c0dd13c49d.png) 

*** 

## CATEGORIES: 

## 2. Under Reservation

**`Under Reservation`** category is where students who booked a lesson can find lesson info.  

![under reservation](https://gyazo.com/a68a1a592fc7386180928e123a11fec2.png)

*** 

**2.1 Change Teaching Materials** 

Every time the student changes the teaching material, the teacher receives an email. 

<img src="https://gyazo.com/4320c6a35f34e61c78c597214809cc3f.png" alt="changematerial" width=630 height=500 /> 

*** 

**2.2 Cancel Reservation** 

Student cancels the reservation. Once completed, the reservation will be remove from the **`Under Reservation`** category and will be moved to **`Cancel Already`** category. 

![cancel reservation](https://gyazo.com/e2dee818acda8f1fbcac7ec2a50dc41a.png)

*** 

## 2. Lesson Completed 

If the reservation status is completed, the reservation will be moved to **`Lesson Completed`** category. 

*** 

## 3. Cancel Already

what if the teacher cancels? 

// student cancellation works here 

*** 

## 4. All 

lists all the sorting conditions from the under reservation, lesson completion and cancelled ones too. 