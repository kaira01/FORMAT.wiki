```

RESERVATION RULES 
. reservations for early mornings on Monday before 2 am 
. max reservation > 20 lessons > is this simultaneous or not? 
. alternative teacher > https://gyazo.com/0d47dd47d9bb8400c17de2c25b0f1104.png 
. lesson fail > communication errors occur and NC can return the coins in accordance to [coin return policy](http://faq.nativecamp.net/faq/show/5271)
. lesson is not satisfactory (user sends an inquiry to NC)> [coinback guarantee](https://english.fdc-inc.com/campaign/coinback-guarantee)
. reservation cancellation by member >  https://gyazo.com/da24babedf9482c6950b9018a5e0a0c1.png & teacher cancellation (refer to wiki) 
* 7 day free trial members cannot book an eiken lesson 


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

//if the teacher is on standby but the timeslot is almost over https://gyazo.com/0bd720291428fa6349342ce95cfcb7b9.png 

``` 

*** 

## LINKS 

***

1. after the callan lessons, check the issuance of certificate attendance (/certificate)

## 1. Reservation Rules and Guidelines

|Rules|Description| 
|:---:|:---:|
|_Number of Allowed Reservations_|**`Up to 20 times per day`**||
|_Number of reservations with the same teacher_|**`Up to 4 lessons per day`**|
|_Number of allowed cancellations_|**`Up tp 3 times per day`**|
|_Late or Missed Reserved Lessons_|[`screenshot`](https://i.gyazo.com/57204a2fdee01dcf8a98b8476c28ad7c.png)|


*** 

## 2. Cancellation of Lesson 

**2.1 Member Cancellation**

When a student cancels the reservation before the lesson starts, coin return policy is also applied. 

![coin return](https://gyazo.com/d5d448cbc518e5aa8ebbc4927965fc0e.png) 

*** 

**2.2 Teacher's Cancellation** 

|Teacher Cancellation | Description | Coin Return| Apology Coin | 
|:---:|:---:| :---: | :---:|
|Teacher's Auto Cancellation| Teacher is either `OFFLINE` or `NOT STANDBY`  | :heavy_check_mark: | :heavy_check_mark:  | 
|Teacher's Cancellation (0-1)| Teacher cancels reservation within 1 hr | :heavy_check_mark:  | :heavy_check_mark: | 
|Teacher's Cancellation(1-12), (12-24) and (24-)| Teacher cancels reservation more than 1 hr | :heavy_check_mark:| :x:  | 

***

**Alternative Teacher** 

Coin return varies on the following conditions: [`(Other conditions involved)`](https://gyazo.com/18e9e8431b7d9fd9f9f56c09d2ee5396.png) 

![teacher's cancellation guideline](https://gyazo.com/7ed54d858b52c0bd24b21098add9d438.png)

_Other conditions involved:_




*** 

**2.3 Admin Cancellation** 

|Admin Cancellation|Description|Coin Return|Apology Coin |
|:---:|:---:| :---:|:---: | 
|Admin Cancellation (0-1)|Admin cancels the reservation within an hour| :heavy_check_mark: | :heavy_check_mark:  | 
|Admin Cancellation (1-12), (12-24) and (24-)|Admin cancels the reservation more than one hour| :heavy_check_mark:  |:x:| 


*** 

## 3. Cancelling a Lesson (During)

Student exits the lesson while it is still ongoing. On Admin Side, the finish pattern would be **`4`**, which means `Student exit`

<img src="https://gyazo.com/884008a6274886a3c88179003ed8ac60.png" alt="cancelduring" width=535 />



## Callan Level Check Test 

* Changing teaching materials without any Callan background renders this [`display message`](https://gyazo.com/3125fd34ac2d08928ffbcbec1a144cab.png) 
* Students can only book a Callan lesson by going to teacher's profile and choosing  [`"Reserve"`](https://i.gyazo.com/5d5cf8210e9124a9e75a4e50b56abc06.png). 
* Callan Level Check Test requires **`0`** coins 
* Textbook Change is not possible once reservation is made 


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
   1.1 student cancellation (refer to wiki)  - > screenshot stays the same 
   1.2 email notification   - > 
 
2. teacher cancellation > 
   2.1 teacher is not on standby
   2.2 teacher has network problems 
   2.3 email notification

3. admin cancellation > 
  3.1 refer to admin page (check wiki too)   https://gyazo.com/5bd3f4fca7b3ec138670cc7887877b3a.png //almost the same with student cancel 

4. counselor 
   4.1 is this applicable for teacher conditions? 
   4.2 are the standards applicable? 

```

*** 



*** 
Callan lesson cancellation (teacher's auto cancellation) > https://gyazo.com/279249b10bf54e2205a73f4de0c95166.png 
