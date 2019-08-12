*** 
<a name="top">

### LINKS  

1. [Sudden Lesson (Lesson Now)](#sudden)
   * 1.1 [Lesson Finish](#finish)
   * 1.2 [Lesson Fail](#fail)
   * 1.3 [Lesson Cancellation](#cancel)

</a>

*** 

<a name="sudden">

## 1. Sudden Lesson (Lesson Now) 

On teacher's profile, students can choose the [`"Go to Lesson Now"`](https://gyazo.com/5d5cf8210e9124a9e75a4e50b56abc06.png) button to start a sudden lesson. 

* Students who are not logged in will see this [`display modal`](https://gyazo.com/268da6e4df0619a4b0c9c37367dea93a.png)
* Instructors who lack some special teaching material badges will see this [`display modal`](https://gyazo.com/98418169f7eebd061dab98fa1c6ca559.png)

**Possible Scenarios:** 

|Conditions|Expected Results|
|:---:|:---:|
|_check whether user has been blocked or not_| redirect to `(/waiting/)`|
|_no instructor ID in onair data_|redirect to `(/)`|
|_overlapping reservation_ |redirect to `(/waiting/detail/)`|

*** 

**Controller Name:** `WaitingController/start` &nbsp; **Routes:** `/waiting/class`

![waiting class](https://gyazo.com/89136cf780da4c3c2ec40969333463b6.png)

***  

**Various Menus/ Settings**

* [`Reconnect button when you need help`](https://gyazo.com/c12e711be53173c44bc491b052f611ad.png) - display dialog which suggest clicking the `reconnect button` for network-related issues 
* [`Teacher's Image with Chatbox`](https://gyazo.com/626d9393399e7d3478cbf81ea3340608.png) - teacher's image and chat box 
* [`Change Teaching Materials`](https://gyazo.com/478b858557e432d0174aa4aed2ea69c8.png) - changing the teaching material also changes the display contents found at the left side of the screen
* [`Memo`](https://gyazo.com/3df4192a42274e9de287e0665d5bda2f.png) - students can write down notes which they can review on or after a lesson
* [`Translation`](https://gyazo.com/9c93b35bb8591e10dae07ea39adc52c2.png) - lets the students translate words or sentences from one language to another 
* [`Help`](https://gyazo.com/512687572496e8f33858008ec2a43b54.png) - provides solutions on common audio and other communication problems 
* [`Help Phrase`](https://gyazo.com/593565f649d25017f4c415d944190874.png) - contains frequently used words and their corresponding Japanese translations 
* [`Font Size`](https://gyazo.com/4f09a8556348ac8ef13db882e0794dee.png) - allows user to adjust the font size of chat box from small to large or vice versa 

*** 

**Communication Error**

<img src="https://gyazo.com/9371e733d714b6ce6e3f0b3595e46be5.png" alt="communicationerror" width=650 height=320 />


*** 

<a name="finish">

### 1.1 Lesson Finish 

On Admin side, the [`Finish Pattern`](https://gyazo.com/0fee223d1f98b13328c62ea0ed4c7d6e.png) would be `1`. This means that the lesson is finish.  


**Controller Name:** `LessonFinishController` &nbsp; **Routes:** `/lesson-finish/*`

<img src="https://gyazo.com/26bb1a3d9a046d5803600255582176a8.png" alt="lessonfinish" width=650 /> 


*** 

**Questionnaires:**

> Q1: **How was the Communication Status**
  
<img src="https://i.gyazo.com/17130b93ebf020613c6c9ff596facefc.png" alt="communication" width=650 height=520 />

*** 

> Q2: **How was the Content of the Teaching Material**

<img src="https://gyazo.com/b346ffdf4b88b1e1948a832c07435527.png" alt="content" width=650 height=320 />

*** 

> Q3: **How was the Teacher taught** 

<img src="https://gyazo.com/b3b7f40f9ae973b1922b9915567e2f74.png" alt="teacherrate" width=650 height=550 />

*** 

**Thank You for the Cooperation**

Students can choose between changing or not changing the [`teaching material selection`](https://i.gyazo.com/050514273058476a27bac454abc1e97d.png) which will be use in the next lesson. 

<img src="https://gyazo.com/f1e74ef756bb80fbb6969a94fdee6a0f.png" alt="cooperation" width=650 height=320 /> 
 
***  

**Thank You for the Lesson** 

![thank you for the lesson](https://gyazo.com/d711731975c44d0f650a2dfe7423d24c.png) 

</a>

*** 

<a name="fail">

### 1.2 Lesson Fail

On Admin side, the [`Finish Pattern`](https://gyazo.com/0fee223d1f98b13328c62ea0ed4c7d6e.png) would be `0`. This means that the lesson is unfinished. 

[view link](https://github.com/VJSOL/NativeCamp/blob/master/user/View/LessonFail/index.php)

**Controller Name:** `LessonFailController` &nbsp; **Routes:** `/lesson-fail/*`

There are reasons why a lesson fail: 
* The teacher is in the lesson (講師がレッスン中になった)
* Teacher is no longer in standby (講師がスタンバイ状態ではなくなった)
* Other communication errors (その他の通信エラー)

</a>

*** 

<a name="cancel">

### 1.3 Lesson Cancellation 

On Admin side, the [`Finish Pattern`](https://gyazo.com/0fee223d1f98b13328c62ea0ed4c7d6e.png) would be `4`. This means that the student exits the class. 

* Questionnaires will still follow and would prompt users to answer them _(refer to the questionnaires above)_

<img src="https://gyazo.com/884008a6274886a3c88179003ed8ac60.png" alt="lessoncancel" width=650 />

</a>

</a>

<br />

[Back to TOP](#top)
