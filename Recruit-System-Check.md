## 2. System Check 

System check allows the teacher to check device settings (_browser, camera, microphone and audio quality_). If all are **'OK'**, teacher proceeds to > **5: Admin Checks Camera**

**Controller Name:** `RecruitSystemCheckController` &nbsp; **Routes:** `/recruit/system_check`

![system check](https://gyazo.com/d695c7681469975a7a3fdc63182f98bd.png)

*** 

_Response = 'No'_

> If teacher found any problems with the device, checking the **'No'** radio button displays this kind of view 

![response is no](https://gyazo.com/25215ce0c90d8057293ffcd965f32191.png) 

*** 

**Troubleshooting** 

Displays guidelines on how to troubleshoot devices which will prompt teachers to tick the **'YES'** radio button

**Controller Name:** `RecruitSystemCheckController/troubleshooting` &nbsp; **Routes:** `/recruit/troubleshooting`

![troubleshooting](https://gyazo.com/f7100e7f7db21cf5020f2423b45ea966.png)

***  

### System Check Camera  

After the system check, teacher redirects to this page where an admin will check the devices and the appearance and background of teacher. 

**Controller Name:** `RecruitSystemCheckController/system_check_camera` &nbsp; **Routes:** `/recruit/system_check_camera` 

![system check camera](https://gyazo.com/9e725bd109fd8086958a287dc6f101a5.png) 

*** 

### System Check Chat 

**Controller Name:**`RecruitSystemCheckController/system_check_chat` &nbsp; **Routes:** `/recruit/system_check_chat`

```
1. "lesson on air not found" msg will display if updated=TRUE, and redirect user to /recruit/system_check 
2. Not available view (displays when system check is unavailable and would redirect the applicant to /recruit/system_check_camera)> /Recruit/SystemCheck/unavailable_system_chat 
3. if failed, redirect to logout page 
4. pass, retry and failed will require screenshots 
```
![system check chat](https://gyazo.com/00e15a53272e20859aa1606e87e20e64.png)

***  

### Quiz / Questionnaire  

After the system check is completed/ finished, this pop-up modal appears: 

**Controller Name:** `RecruitTeacherExamController/quiz` &nbsp; **Routes:** `/recruit/quiz`

![how was the service from the staff](https://gyazo.com/b39a8cc70ab67297b25ca40e62849407.png) 

<br />

![thank you for the time](https://gyazo.com/a0adf469656c874fc2bf55554040b856.png)



