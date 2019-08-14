```
//GUIDELINES I HAVE TO CONSIDER 
* refer to standards on student cancellation for more info Or check this one out [link](https://english.fdc-inc.com/usage/reservation_rules)
* what if student enroll on a lesson with low coins? 



BEFORE THE LESSON 
. student follows the suggested steps, success ? fail ? 
. what if something happens in between reservation? for example: maintenance, network error etc. 
. check the controller ! 


RESERVATION RULES 
. span 7 days-10 mins (longest to shortest period)
. alternative teacher > what happens to this ? 
. reservation cannot be cancelled during regular maintenance (Monday 2-6 am) what will happen here? reschedule? what if teacher opens a slot during maintenance period? 
. reservations for early mornings on Monday before 2 am 
. max reservation > 20 lessons > is this simultaneous or not? 
. max reservation w/ same teacher > 4 times; more than 4 is possible as long the dates are different 
. late or missed reservations > https://gyazo.com/57204a2fdee01dcf8a98b8476c28ad7c.png 
. alternative teacher > https://gyazo.com/0d47dd47d9bb8400c17de2c25b0f1104.png 
. lesson fail > communication errors occur and NC can return the coins in accordance to [coin return policy](http://faq.nativecamp.net/faq/show/5271)
. lesson is not satisfactory (user sends an inquiry to NC)> [coinback guarantee](https://english.fdc-inc.com/campaign/coinback-guarantee)
. reservation cancellation by member >  https://gyazo.com/da24babedf9482c6950b9018a5e0a0c1.png & teacher cancellation (refer to wiki) 
 . sending message requires 20 coins > refer to coin history 


** 

CALLAN 
. level check test first (after test, teaching materials are required)
. demo is presented if check test ends early 
. business and kids course don't have level check test 
. after check test, can student immediately purchase the required teaching materials? 
. after the lesson, results will be communicated via message from the teacher 
. on teacher's side, make sure to check this page > https://gyazo.com/e87c16cf628f446b4e319e36ce53fffe.png
. additional guideline > https://gyazo.com/e3bc0115dee9ad3691908ac1017c1c7a.png
. purchase method > https://gyazo.com/29d2be7c8ccd468ae2d2165411c82781.png (ebook and paperback are two options)
. who decides the callan level of a student? possibly the teacher 

** 

EIKEN 
. Members during the 7-day free trial period cannot reserve lessons for Eiken® secondary exam materials.

``` 

*** 

## LINKS 



***

## 1. Rules of Booking a Lesson 

> [screenshot](https://gyazo.com/5b0a4495ccb47397c2f4730f96862f73.png)

**Controller Name:** `UsageController/reservation_rules` 

*** 

## Callan Level Check Test 
* Students can book a lesson by going to teacher's profile and choosing  [`"Reserve"`](https://i.gyazo.com/5d5cf8210e9124a9e75a4e50b56abc06.png). 
* Members can attend a Callan Lesson (level check test, courses and teaching materials )from eligible teachers only. [`Example of Eligible Callan Teachers`](https://gyazo.com/08cb22e354add2507871fb1a97064af9.png)
* Callan Level Check Test requires **`0`** coins 
* Textbook Change is not possible once reservation is made 

//recheck the send message (-20) maybe the reflection time is adjusted



finish 

fail 


* 
### Callan Level Check Test

![callan level check test](https://gyazo.com/516aa6eaf0df3aba45716ddca805e18a.png)

**

### Alternative Teacher 

![alternative teacher](https://gyazo.com/08b9c89b29c4d79625a8229c173756e1.png)

** 

## Confirmation of Reservation Details 

![confirmation of reservation details](https://gyazo.com/d7506977f0d5deee09265afafc3f8f25.png)

** 

## Could Not Make A Reservation 

* student reserve within 0-10 mins 

![could not make a reservation](https://gyazo.com/22bbc763028eb27ab834360f8f890d9a.png)

** 

## Booking is Done

![booking is done](https://gyazo.com/c866ac3ff2d1648a4503fdd30e129ca7.png)


*** 



**Possible Scenarios:**

|Condition|Expected Result|
|:---:|:---:|
|_teacher has no data_|redirect the student to `/mypage?err=invalid_teacher`|
|_no chat hash_|redirect student to `/mypage?err=no_lessononair`|
|_empty chat hash_|redirect student to `/mypage?err=no_lesson_onair_chathash`|
|_fail membership type_|redirect student to `/payment/payment_credit_register` |
|_free users_|redirect student to `/plan/trial`|
|_user not login_|[`expected page view`](https://gyazo.com/3a8e0fee4a579a991e9b72d608387720.png)|


1. student cancellation >
   1.1 student cancellation (refer to wiki)
   1.2 email notification 
 
2. teacher cancellation >
   2.1 teacher is not on standby
   2.2 teacher has network problems 
   2.3 email notification

3. admin cancellation > 
  3.1 refer to admin page (check wiki too)   

4. counselor 
   4.1 is this applicable for teacher conditions? 
   4.2 are the standards applicable? 

```

*** 



*** 
Callan lesson cancellation (teacher's auto cancellation) > https://gyazo.com/279249b10bf54e2205a73f4de0c95166.png 
