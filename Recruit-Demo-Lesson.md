## 4. Demo Lesson 

Teacher can start a demo lesson with an Admin and Admin evaluate the teacher's performance accordingly (_pass, fail or retry_) 

**Controller Name:** `RecruitDemoLessonController` &nbsp; **Routes:** `/recruit/demo_lesson`

![demo lesson](https://gyazo.com/c422fc288c094a2fc598a61524215489.png)

*** 

### Demo Lesson Self Check 

**Controller Name:** `RecruitDemoLessonController/selfCheck` &nbsp; **Routes:** `/recruit/demo_lesson/self_check`

![demo lesson self check](https://gyazo.com/113d7fc3efa1f466cca43901624f821d.png) 

*** 

### Recruit Demo Lesson (Not Standby) 

Once the teacher goes to a **`Demo Lesson`**, the default status would be Not Standby. A short lesson instruction display modal appears first before the replica of a teacher screen 

![lesson instruction](https://gyazo.com/aac0ff3efaa75789d585f891d52640ea.png)

**Controller Name:** `RecruitDemoLessonController/not_standby` &nbsp; **Route:** `/recruit/demo_lesson/not_standby`

![demo lesson not standby](https://gyazo.com/42b70bf98b4eefc99e2880db74858811.png)


### Recruit Demo Lesson (Standby)

Teacher decides to Go **`Standby`** and start a demo lesson with an Admin. This is the sixth (6) step in completing the Application. 

**Controller Name:** `RecruitDemoLessonController/chat` &nbsp; **Routes:** `/recruit/demo_lesson/chat`

![demo lesson chat](https://gyazo.com/59d3600b1bef9449de0085971c175155.png)

*** 

```
#this area needs improvement 

Conditions: 

[class was disconnected](https://gyazo.com/95df9af8a3c2727bd860dd16588dbfd6)

```

Admin can either end the lesson or consume the lesson period (25 minutes). Once demo lesson ends, this modal appears: 

![demo lesson ends](https://gyazo.com/55b7bdcb77d889662223eeed0ff67e34.png)

***   

### Recruit Demo Lesson Results 

Once demo lesson ends, results are judged by the Admin: 

**Controller Name:** `RecruitDemoLessonController/results` &nbsp; **Routes:** `/recruit/demo_lesson/results`

These modals appear consecutively : quality of service staff (https://gyazo.com/6611a9013dd304143634f9683fac398e.png) & 
feedback (https://gyazo.com/1dc8d7c05963bef0a0d8ae27f5ae6b39.png)

*** 

_Results:_ //these results can only be set by Admin 

1. Pass 

![teacher pass](https://gyazo.com/c212456fbe53c18e446162a034385509.png)

*** 

2. Retry (can be manually adjusted in Admin; teacher will have to retry the demo lesson until pass result is confirmed)

![retry](https://gyazo.com/290ed24418ac77acc33d792768f3c2d0.png)

*** 

3. Fail (if the result is fail, teachers will have to sign out)

![fail](https://gyazo.com/f49fe3a56a0d88cc33225031ee67b442.png)


*** 

4. Scoring (Admin changes the demo lesson result to scoring; teachers wait for the result before proceeding to next step)

![scoring](https://gyazo.com/23a2aa8589923d318f6500beb9a1c249.png) 

