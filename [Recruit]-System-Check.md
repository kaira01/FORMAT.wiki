<a name="top">

## 2. System Check 

System check allows the teacher to check devices. If all are **`OK`**, recruit proceeds to the next step. 

**Controller Name:** `RecruitSystemCheckController` &nbsp; **Routes:** `/recruit/system_check`

![system check](https://gyazo.com/d695c7681469975a7a3fdc63182f98bd.png)

</a>

*** 

If response = **'No'**, this would be the expected view: 

![response is no](https://gyazo.com/25215ce0c90d8057293ffcd965f32191.png) 

*** 

> **Troubleshooting** 

Displays list of troubleshooting guidelines which will help the teacher during system check. 

**Controller Name:** `RecruitSystemCheckController/troubleshooting` &nbsp; **Routes:** `/recruit/troubleshooting`

![troubleshooting](https://gyazo.com/f7100e7f7db21cf5020f2423b45ea966.png)

***  

### System Check Camera  

An admin will check the recruit's device, appearance, background, etc. in real time setting. 

**Controller Name:** `RecruitSystemCheckController/system_check_camera` &nbsp; **Routes:** `/recruit/system_check_camera` 

![system check camera](https://gyazo.com/9e725bd109fd8086958a287dc6f101a5.png) 

*** 

### System Check Chat 

A camera check test is performed by the Admin. Admin decides the result (_pass, retry or fail_)

|Possible Scenarios|Expected Output|
|:---:|:---:|
|_check demo available time_| render **`/Recruit/SystemCheck/unavailable_system_chat`** view |
|_system check fail_|redirect recruit to logout page|
| _if sys_chk_status is equals to '3'_| redirect recruit to the previous page: **`/recruit/system_check_camera`**| 

<br />

**Controller Name:**`RecruitSystemCheckController/system_check_chat` &nbsp; **Routes:** `/recruit/system_check_chat`

![system check chat](https://gyazo.com/00e15a53272e20859aa1606e87e20e64.png)

***  

> **Quiz / Questionnaire**  

After the system check is completed/ finished, these modals will appear (in order):

**Controller Name:** `RecruitTeacherExamController/quiz` &nbsp; **Routes:** `/recruit/quiz`

<img src="https://gyazo.com/b39a8cc70ab67297b25ca40e62849407.png" alt="quiz" width=1000 />

*** 

<img src="https://gyazo.com/a0adf469656c874fc2bf55554040b856.png" alt="feedbackresponse" width=1000 />

<br />

[Back to TOP](#top)



