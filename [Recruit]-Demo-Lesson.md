<a name="top">

## 4. Demo Lesson 

* [STEP 1: Recruit Demo Lesson (Not Standby)](#notstandby)
* [STEP 2: Recruit Demo Lesson (Standby)](#standby)
* [STEP 3: Recruit Demo Lesson (Results)](#result)
* [STEP 4: Learning Kit 2](#learning)
* [STEP 5: Start Quiz](#quiz)

***

Recruit starts a demo lesson with an Admin and Admin evaluate the teacher's performance. (_pass, fail or retry_) 

**Controller Name:** `RecruitDemoLessonController` &nbsp; **Routes:** `/recruit/demo_lesson`

![demo lesson](https://gyazo.com/c422fc288c094a2fc598a61524215489.png)

</a>

*** 

> **Demo Lesson Self Check** 

Starting a demo lesson opens the demo lesson self check. 

**Controller Name:** `RecruitDemoLessonController/selfCheck` &nbsp; **Routes:** `/recruit/demo_lesson/self_check`

![demo lesson self check](https://gyazo.com/113d7fc3efa1f466cca43901624f821d.png) 

*** 

<a name="notstandby">

### [STEP 1] Recruit Demo Lesson (Not Standby) 

Next step button is clicked and this page appears. This [`modal`](https://gyazo.com/aac0ff3efaa75789d585f891d52640ea.png) displays first. If there is lesson on air, redirect to chat page **`/recruit/demo_lesson/chat`**

**Controller Name:** `RecruitDemoLessonController/not_standby` &nbsp; **Route:** `/recruit/demo_lesson/not_standby`

![demo lesson not standby](https://gyazo.com/42b70bf98b4eefc99e2880db74858811.png)

</a>

***
<a name="standby">

### [STEP 2] Recruit Demo Lesson (Standby)

Recruit teacher goes to **`Standby`** and starts a lesson with an Admin. If there is no available time for demo, recruit redirects to **`/recruit/demo_lesson`**

**Controller Name:** `RecruitDemoLessonController/chat` &nbsp; **Routes:** `/recruit/demo_lesson/chat`

![demo lesson chat](https://gyazo.com/59d3600b1bef9449de0085971c175155.png)

*** 

> **Class was Disconnected**

Disconnection happens and recruit is prompted to refresh the page and start a demo lesson again. 

<img src="https://gyazo.com/95df9af8a3c2727bd860dd16588dbfd6.png" alt="disconnect" width=600 />

*** 

Admin can either end the lesson or consume the lesson period (25 minutes). Once demo lesson ends, this modal appears: 

<img src="https://gyazo.com/55b7bdcb77d889662223eeed0ff67e34.png" alt="demolessonends" width=600 />

</a>

***   

<a name="result">

### [STEP 3] Recruit Demo Lesson Results 

Once demo lesson ends, results are judged by the Admin: 

**Controller Name:** `RecruitDemoLessonController/results` &nbsp; **Routes:** `/recruit/demo_lesson/results`

*** 

_Results are only set by the Admin:_ 

|Result|Description|Screenshot|
|:---:|:---:|:---:|
|_1. PASS_|Recruit passed the demo lesson and will proceed to the next step|![teacher pass](https://gyazo.com/c212456fbe53c18e446162a034385509.png)|
|_2. RETRY_|Recruit will have to retake the demo lesson|![retry](https://gyazo.com/290ed24418ac77acc33d792768f3c2d0.png)|
|_3. FAIL_|If the result is fail, recruit will have to sign out of the page|![fail](https://gyazo.com/f49fe3a56a0d88cc33225031ee67b442.png)|
|_4. SCORING_|If the result is scoring, teacher will have to wait for admin to update the test result|![scoring](https://gyazo.com/23a2aa8589923d318f6500beb9a1c249.png)|
 
</a>

***

<a name="learning"> 

### [STEP 4] Learning Kit 2 

Recruit can read the learning kit guidelines or start the quiz 

**Controller Name:** `RecruitTeacherExamController/learning_kit_2` &nbsp; **Route:** `/recruit/learning_kit_2`

![learning kit2](https://gyazo.com/93c923ccb9d259af374f7df234ed9421.png)  

***

> **Learning Kit Guidelines**

Recruits can also check the textbook details of a particular textbook or read the guidelines: 

![learning kit2](https://gyazo.com/df78e830c9573fcefb27edf4de0f0d4f.png)

***

> **Textbook Detail** 

Displays the details of a particular textbook (refer to example below)

**Controller Name:** `RecruitTeacherExamController/textbook_detail` &nbsp; **Routes:** `/recruit/textbook_detail`

![sample txtbook detail](https://gyazo.com/b3d59a01c7aadebbff7a8337529ba75a.png)


</a>

***

<a name="quiz">

### [STEP 5] Start Quiz

Quizzes include the Grammar Entry (beginner, middle and advanced), Freetalking, Daily News, Intercultural Communication (Culture) and Travel English. 

**Controller Name:** `RecruitTeacherExamController/quiz_2_input` &nbsp; **Route:** `/recruit/quiz_2-input/*`  

![recruit quiz 2](https://gyazo.com/9cfe15beabcc8eef2df2627e7de005ac.png)

***  

After answering each quiz, the teacher will redirect here. This will display the status of the quiz. Check marks (:heavy_check_mark:) are added for quizzes already taken. If the previous exam has no answer, redirect to **`/recruit/quiz_2`** 

![status](https://gyazo.com/39d8dbad4b85562fe88594480751ca53.png) 

*** 

Once all quizzes are taken and completed, this would be the expected view: 

![quiz 2](https://gyazo.com/a552db99fbe030800f9fd46e0d7c67f9.png) 

</a>

<br />

[Back to TOP](#top)
