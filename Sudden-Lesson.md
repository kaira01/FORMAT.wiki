```
TRY THE COUNSELOR on staging with marj account (check the WaitingController for more ideas)

//these would need purchase of teaching materials before a lesson will be done
//retrace your steps similar to a normal lesson; always check the controller 

SUDDEN CALLAN RESERVATION 
SUDDEN TOEIC RESERVATION 
SUDDEN EIKEN RESERVATION 
***


LESSON FAIL AND LESSON FINISH 

```
*** 

### LINKS  

<details><summary>1. Sudden Lesson(Lesson Now)</summary><p>

   * [Before the Lesson](#beforelesson)
   * [During the Lesson](#duringlesson)
   * [After the Lesson](#afterlesson)

</p></details>

<details><summary>2. Reserved Lesson(Booking Lesson)</summary><p>

   * [Before the Lesson](#before)
   * [During the Lesson](#during)
   * [After the Lesson](#after)
 
</p></details>

*** 

## 1. Sudden Lesson / Lesson Now 

<a name="beforelesson">

> ### Before the Lesson 

On Teacher's Profile, student chooses the [`Go to Lesson Now`](https://gyazo.com/2e3eff9cb22940fc1e09bef623062049.png) button

</a>

*** 

<a name="duringlesson">

> ### During the Lesson 

```(Finish and Fail)```

**The Lesson Was Completed**

![lesson completed](https://gyazo.com/fcd17e913586b46f8b08b59cdd86bb21.png)

*** 

**Change Teaching Material**

![change teaching material](https://gyazo.com/44cff22629c716253c01174070996751.png)

*** 

**Reconnect Button When You Need Help**

![reconnect button when you need help](https://gyazo.com/c12e711be53173c44bc491b052f611ad.png)

*** 

**Student's Lesson View**

**Controller Name:** `WaitingController/startClass` &nbsp; **Routes:** `/waiting/class`

![waiting class](https://gyazo.com/89136cf780da4c3c2ec40969333463b6.png)

***  

**Various Menus/ Settings**

* Teacher's Profile with Chatbox > [`link`](https://gyazo.com/626d9393399e7d3478cbf81ea3340608.png) 
* Change Teaching Materials > [`link`](https://gyazo.com/478b858557e432d0174aa4aed2ea69c8.png)
* Memo > [`link`](https://gyazo.com/3df4192a42274e9de287e0665d5bda2f.png)
* Translation > [`link`](https://gyazo.com/9c93b35bb8591e10dae07ea39adc52c2.png) 
* Help > [`link`](https://gyazo.com/512687572496e8f33858008ec2a43b54.png)
* Help Phrase > [`link`](https://gyazo.com/593565f649d25017f4c415d944190874.png)
* Font Size > [`link`](https://gyazo.com/4f09a8556348ac8ef13db882e0794dee.png)

*** 

**Cancel/ End Lesson**

Student decides to [`exit`](https://gyazo.com/51ae0d060317f758382bc1a69ec79d99.png) the lesson. 

![cancel /end lesson](https://gyazo.com/884008a6274886a3c88179003ed8ac60.png) 

```
**Chat Logs**

![chat logs](https://gyazo.com/00b40a9c45c840ec8a058d53e4b04ba1.png)

```

</a>

***  

> ### After the Lesson 


*** 




LESSON FINISH 
routes > lesson-finish/randomnumber 
I LEFT THE ROOM. PLEASE COOPERATE WITH QUESTIONNAIRE TO IMPROVE LESSON QUALITY. HOW WAS THE COMMUNICATION STATUS? > https://gyazo.com/28babc00bb74567c69ad11031ef90dd5.png 
  * THUMBS DOWN > https://gyazo.com/17130b93ebf020613c6c9ff596facefc.png 
HOW WAS THE CONTENT OF THE TEACHING MATERIAL >  https://gyazo.com/43177d55d367811413d44650d97889b8.png 
  * THUMBS DOWN > https://gyazo.com/cbb35d88b7dc7f22062e02e0185f2ff9.png 
HOW WAS THE TEACHERNAME INSTRUCTOR TAUGHT > https://gyazo.com/1c98dda7510b452cfa6099c993cb8896.png (star ratings range from needs to be improved and very good)
  * with the addition of comments > https://gyazo.com/e1992e4f142a35ca48b129ff35e75c4c.png 
  * rule https://gyazo.com/ff3dd58ed9234cd0cb7eaa3feca99961.png 
THANK YOU FOR YOUR COOPERATION ; DO YOU WANT TO CONTINUE TO CHANGE THE TEACHING MATERIALS YOU USE NEXT TIME> https://gyazo.com/2d089d60e3ad7b8fa3d85051e14a931f.png 
  * CHANGE SELECTION > https://gyazo.com/050514273058476a27bac454abc1e97d.png 
THANK YOU FOR THE LESSON > https://gyazo.com/4bde620634806eee4e2db7f7eba3a4fe.png  


AFTER LESSON 
CHECK MEMO / NOTE 
CHECK LESSON HISTORY 
CHECK LESSON MESSAGE
CHECK CHAT LOGS 



1.2 During the Lesson (Complete and cancelled)


1.3 After the Lesson 

* pop up modals 
* reservation list 
* coin #
2. Reserved Lesson 

```

```
// this is on `/waiting/details/tid`
// include teachers profile explanation 
// for more ideas on the lesson status esp apology lists, cancellation and more > visit the mypage

// not login > https://gyazo.com/268da6e4df0619a4b0c9c37367dea93a.png 

```

SUDDEN LESSON > 

RESERVED LESSON 

## 1. Before a Lesson

[]https://gyazo.com/16b484d9f5e4128a553b7ba79b5ad480.png 

1.1 Reservation Alternative Instructor 

https://gyazo.com/421ebcfaf570a7764215b4d068416ad6.png 

1.2 Confirm Reservation 

https://gyazo.com/d38f4155fa517ef5d4368876b86fdd44.png 

1.3 Reservation is Done/ Confirmed (/check documentation for the eng screenshot for register with google calendar)

https://gyazo.com/a20e2d0e77dd117fed944dd492138de9.png 

register with Google Calendar > https://gyazo.com/febf8a3b102dbe59185bdc1449ccb61e.png 

*** 

2. Lesson Cancellation (automatic ())

2.1 on Mypage, apology modal container pops up > refer to this https://github.com/VJSOL/NativeCamp/blob/master/user/Controller/MyPageController.php#L657-L677 

2.2 on waiting/reviews/tid  

schedule form https://gyazo.com/493dffd25b3a0bc3c915ea388610bff4.png 

cancel completed https://gyazo.com/c032a95c3bb053cbd3ac2c8c49abc4e2.png 



*** 

3. Sudden Lesson 

***

4. Reserved Lesson 

```
on MypageController

. apology modal > reservation is cancelled by teacher
. checkifteacherisonstandby
. getcounselor



https://gyazo.com/98418169f7eebd061dab98fa1c6ca559.png > the selected teaching material can only be used by instructors with special teaching material badges 

