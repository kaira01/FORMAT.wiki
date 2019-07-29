## Cron Schedules 

```
//resume here
cron timing 
description 
tables affected
remarks 

```

**1. UserStats** 
> 0 1 * * * 

> _“At 01:00.”_

**2. SendMailMagazin** 
> */10 * * * *

> _“At every 10th minute.”_

**3. SendMailLessonSchedule** 
> 25,55 * * * *

> _“At minute 25 and 55.”_

**4. TeacherRanking** 
> 20 1 1,16 * *

> _“At 01:20 on day-of-month 1 and 16.”_

**5. WorkingStatus** 
> 5 * * * *  

> _“At minute 5.”_

> **Remarks:** slack working status monitor

**6. LessonOnair** 
> */2 * * * * 

> _“At every 2nd minute.”_

**7. StatusMatch**
> */1 * * * *

> _“At every minute.”_

**8. TeacherFeature**
> 5 6 * * *

> _“At 06:05.”_

**9. InstructorUptime 1** 
> 50 1 * * *

> “At 01:50.”

**10. InstructorUptime 2** 
> 10 2 * * *

> “At 02:10.”

**11. InstructorUptime 3**
> 30 2 * * *  

> “At 02:30.”

**12. InstructorUptime 4**
> 50 2 * * *

> “At 02:50.”

**13. HomeTeacherLessonIncentive**
> 30 1 * * * 

> “At 01:30.”

> **Remarks:** Home teacher lesson incentives (NC-3388)

**14. TeacherRatingLesson** 
> 15 0 * * *

> “At 00:15.”

> **Remarks:** teacher rating for API

**15. Payment** 
> 20 0 * * *

> “At 00:20.”

> **Remarks:**  zeus payment

//continue here [link](https://github.com/VJSOL/NativeCamp/blob/master/.provision/jenkins/configuration/cron_host_52.193.149.250.conf#L43)




