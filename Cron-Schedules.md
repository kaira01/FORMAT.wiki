## Cron Schedules 

**FORMAT 1**

||Cron Schedule Expressions|Descriptions|Remarks|
|:---:|:---:|:---:|:---:|
|ClassCancellation |0,30 * * * * |_“At minute 0 and 30.”_|NC-889|
|DeactivatedUserChecker|0 10 * * *|_“At 10:00.”_|added checker 2016/1/20 |
|GlobalSalesManagement|2 0 * * * |_“At 00:02.”_| |
|HomeTeacherLessonIncentive|30 1 * * *|_“At 01:30.”_|Home teacher lesson incentives (NC-3388) |
|InstructorUptime 1|50 1 * * * |_“At 01:50.”_| |
|InstructorUptime 2 |10 2 * * *|_“At 02:10.”_| |
|InstructorUptime 3 |30 2 * * *|_“At 02:30.”_| |
|InstructorUptime 4|50 2 * * *|_“At 02:50.”_| |
|LessonOnair|*/2 * * * *|_“At every 2nd minute.”_| |
|Notification|*/5 * * * *|_“At every 5th minute.”_|to udpate announcements in notifications |
|Payment |20 0 * * * |_“At 00:20.”_|zeus payment |
|PaymentAndroid|43 0,6,12,18 * * * |_“At minute 43 past hour 0, 6, 12, and 18.”_| |
|PaymentIos|43 5,11,17,23 * * *|_“At minute 43 past hour 5, 11, 17, and 23.”_| |
|PaymentRetry|20 1 1,6,11,16,21,26,31 * * |_“At 01:20 on day-of-month 1, 6, 11, 16, 21, 26, and 31.”_| auto settlement retry for failed user (NC-1356) |
|SalesManagement|2 0 * * *|_“At 00:02.”_| |
|SendMailMagazin|*/10 * * * *|_“At every 10th minute.”_| |
|SendMailLessonSchedule|25,55 * * * *|_“At minute 25 and 55.”_| |
|StatusMatch|*/1 * * * *|_“At every minute.”_| |
|TeacherBreaktimeDetail|5 1 * * |_“At 01:05.”_|to update yesterday's teacher breaktime that was not stopped properly |
|TeacherFeature|5 6 * * *|_“At 06:05.”_| |
|TeacherRanking|20 1 1,16 * *|_“At 01:20 on day-of-month 1 and 16.”_| |
|TeacherRatingLesson |15 0 * * *|“At 00:15.”|teacher rating for api |
|UpdateTeacherRatingsLesson|15 1 * * * |_“At 01:15.”_|Fixes teacher's ratings for API (NC-1346)|
|UserStats|0 1 * * * |_“At 01:00.”_| |
|WorkingStatus|5 * * * * |_“At minute 5.”_|slack working status monitor |


***

**FORMAT 2**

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

