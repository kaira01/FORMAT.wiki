***

<a name="top">

## LINKS 

<details><summary>System Configuration</summary><p>

1. [UserStats](#userstats)
1. [SendMailMagazin](#sendmail)
1. [SendMailLessonSchedule](#lessonschedule)
1. [TeacherRanking](#teacherranking)
1. [WorkingStatus](#workingstats)
1. [LessonOnair](#lessononair)
1. [StatusMatch](#statusmatch)
1. [TeacherFeature](#teacherfeature)
1. [InstructorUptime 1](#instructor1)
1. [InstructorUptime 2](#instructor2)
1. [InstructorUptime 3](#instructor3)
1. [InstructorUptime 4](#instructor4)
1. [HomeTeacherLessonIncentive](#hometeacher)
1. [TeacherRatingLesson](#teacherratinglesson)
1. [Payment](#payment)
1. [PaymentRetry](#paymentretry)
1. [PaymentIos](#paymentios)
1. [PaymentAndroid](#paymentandroid)
1. [SalesManagement](#salesmgmt)
1. [GlobalSalesManagement](#globalsalesmgmt)
1. [TeacherBreaktimeDetail](#teacherbreaktimedetail)
1. [ClassCancellation](#classcancellation)
1. [DeactivatedUserChecker](#deactivateduserchecker)
1. [Notification](#notification)
1. [UpdateTeacherRatingsLesson](#updateteacherratingslesson)

<br />

<details><summary>DISABLED</summary><p> 

1. [payment](#payments)
1. [onairs](#onair)
1. [ProcessList](#processlist)
1. [clear_ebs_folder](#clearfolder)
1. [mysql_clear_process](#clearprocess)
1. [NotifySettlement](#notifysettlement)
1. [LessonOnairWebrtcInformation](#webrtcinfo)
1. [CheckUniqueTime](#checkuniquetime)
1. [UserDailyReports](#usersdailyreports)
1. [PushNotificationSummary](#pushnotifsummary)
1. [NotifyReservation](#notifyreserve)
1. [CheckReplicaStatus](#checkreplicastatus)
1. [SendDailySchedule](#senddailyschedule)
1. [MailWithdrawnUser](#mailwithdrawnuser)
1. [RecruitLessonOnair](#recruitlessononair)
1. [CronDeleteTeacherMonitoring](#crondeleteteachermonitoring)
1. [TeacherUpdateLessonCount](#teacherupdatelessoncount)
1. [ApiTextbookRefreshCache](#apitxtbookrefreshcache)
1. [LessonStatistics](#lessonstatistics)
1. [IrregularUserChecker](#irreguserchecker)
1. [EmailFailedUser](#emailfielduser)
1. [EmailFailedWorldpayUser](#emailfailedworldpayuser)
1. [SendHomeBaseMailMagazin](#sendhomebasemailmagazin)
1. [RefreshScheduledMailmagaMemcache](#refreshscheduled)
1. [ScheduledMailmaga](#scheduledmailmaga)
1. [CsvMailmaga](#csvmailmaga)
1. [CountTeacherPerMinute](#countteacherperminute)
1. [HomeBasedSuddenSlotNA](#homebasedsuddenslot)
1. [OpenedSlotSettlement](#openedslotsettlement)
1. [WorkingReport](#workingreport)
1. [TeacherUpdateStatusFromPrepareOther](#teacherupdatestatusfromprepareother)
1. [CorporateUsage](#corporateusage)
1. [CardAuthMembershipStatus](#cardauthmembershipstatus)
1. [DailyRanking](#dailyranking)
1. [MigrateDailyRanking](#migratedailyranking)
1. [FifteenMinNotify](#fifteenminotify)
1. [WPayment](#wpayment)
1. [WPaymentRetry](#wpaymentretry)
1. [ScheduledMailmagaUsers](#scheduledmailmagausers)
1. [RefreshScheduledMailmagaUsersMemcache](#refreshscheduledmailmaga)
1. [NewUserDailyReports](#newuserdailyreports)
1. [HomeBasedSaveLeftOverCoinsToNextCutoff](#homebasedsaveleftover)
1. [AutoDisplayUserComment](#autodisplayusercomment)
1. [KpiTeacher kpi_teacher](#kpiteacher)
1. [KpiTeacher kpi_teacher_material](#kpiteachermaterial)
1. [CheckCardAuthUserPerDay](#checkcardauthuserperday)
1. [TeacherFreetalkFeature](#teacherfreetalkfeature)
1. [SystemCheckStatistic](#systemcheckstatistic)
1. [GoogleBilling](#googlebilling)
1. [CorporateScheduledDeactivation](#corporatescheduleddeactivation)
1. [Arpu](#arpu)
1. [CheckStudentLateCancellation](#checkstudentlatecancellation)
1. [CancelledScheduleChecker](#cancelledschedulechecker)
1. [SendMailForWithdrawnUsers](#sendformailwithdrawnusers)
1. [KpiUserCallan 2](#kpiusercallan2)
1. [KpiUserCallan 5](#kpiusercallan5)
1. [ZuesSettlementCheck](#zeussettlementcheck)
1. [KpiUserCallan 6](#kpiusercallan6)

</p></details>

</p></details>

</a>

***

## Cron Schedules 

<a name="userstats">

### 1. UserStats
> ``` 0 1 * * * ```
* **Description:** _“At 01:00.”_

</a>

<a name="sendmail">

### 2. SendMailMagazin
> ``` */10 * * * *```
* **Description:** _“At every 10th minute.”_

</a>

<a name="lessonschedule">

### 3. SendMailLessonSchedule 
> ```25,55 * * * *```
* **Description:** _“At minute 25 and 55.”_

</a>

<a name="teacherranking">

### 4. TeacherRanking 
> ```20 1 1,16 * *```
* **Description:** _“At 01:20 on day-of-month 1 and 16.”_

</a>

<a name="workingstats">

### 5. WorkingStatus
> ``` 5 * * * * ``` 
* **Description:** _“At minute 5.”_
* **Remarks:** _slack working status monitor_

</a>

<a name="lessononair">

### 6. LessonOnair 
> ``` */2 * * * * ```
* **Description:** _“At every 2nd minute.”_

</a>

<a name="statusmatch">

### 7. StatusMatch
> ```*/1 * * * *```
* **Description:** _“At every minute.”_

</a>

<a name="teacherfeature">

### 8. TeacherFeature
> ```5 6 * * *```
* **Description:** _“At 06:05.”_

</a>

<a name="instructor1">

### 9. InstructorUptime 1 
> ``` 50 1 * * *```
* **Description:** _“At 01:50.”_

</a>

<a name="instructor2"> 

### 10. InstructorUptime 2 
> ```10 2 * * *```
* **Description:** _“At 02:10.”_

</a>

<a name="instructor3">

### 11. InstructorUptime 3
> ``` 30 2 * * *  ```
* **Description:** _“At 02:30.”_

</a>

<a name="instructor4">

### 12. InstructorUptime 4
> ``` 50 2 * * *```
* **Description:** _“At 02:50.”_

</a>

<a name="hometeacher">

### 13. HomeTeacherLessonIncentive
> ``` 30 1 * * *``` 
* **Description:** _“At 01:30.”_
* **Remarks:** _Home teacher lesson incentives (NC-3388)_

</a>

<a name="teacherratinglesson">

### 14. TeacherRatingLesson 
> ``` 15 0 * * *```
* **Description:** _“At 00:15.”_
* **Remarks:** _teacher rating for API_

</a>

<a name="payment"> 

### 15. Payment 
> ```20 0 * * *```
* **Description:** _“At 00:20.”_
* **Remarks:** _zeus payment (151029 Onishi (requested by mr Koyanagi))_

</a>

<a name="paymentretry"> 

### 16. PaymentRetry
> ```20 1 1,6,11,16,21,26,31 * * ```
* **Description:** _“At 01:20 on day-of-month 1, 6, 11, 16, 21, 26, and 31.”_
* **Remarks:** _auto settlement retry for failed user (NC-1356)_

</a>

<a name="paymentios">

### 17. PaymentIos
> ``` 43 5,11,17,23 * * *```
* **Description:** _“At minute 43 past hour 5, 11, 17, and 23.”_

</a>

<a name="paymentandroid">

### 18. PaymentAndroid
> ```43 0,6,12,18 * * *```
* **Description:** _“At minute 43 past hour 0, 6, 12, and 18.”_

</a>

<a name="salesmgmt">

### 19. SalesManagement
> ``` 2 0 * * *```
* **Description:** _“At 00:02.”_

</a>

<a name="globalsalesmgmt">

### 20. GlobalSalesManagement
> ``` 2 0 * * *```
* **Description:** _“At 00:02.”_

</a>

<a name="teacherbreaktimedetail">

### 21. TeacherBreaktimeDetail
> ``` 5 1 * * * ```
* **Description:** _“At 01:05.”_
* **Remarks:** _to update yesterday's teacher breaktime that was not stopped properly_

</a>

<a name="classcancellation">

### 22. ClassCancellation
> ``` 0,30 * * * * ```
* **Description:** _“At minute 0 and 30.”_
* **Remarks:** _NC-889_

</a>

<a name="deactivateduserchecker">

### 23. DeactivatedUserChecker
> ``` 0 10 * * * ```
* **Description:** _“At 10:00.”_
* **Remarks:** _added checker 2016/1/20_

</a>

<a name="notification">

### 24. Notification
> ``` */5 * * * *```
* **Description:**_“At every 5th minute.”_
* **Remarks:** _to update announcements in notifications_

</a>

<a name="updateteacherratingslesson">

### 25. UpdateTeacherRatingsLesson
> ``` 15 1 * * * ```
* **Description:** _“At 01:15.”_
* **Remarks:** _Fixes teacher's ratings for API (NC-1346)(16/05/03 onishi )_

</a>

***

 ## DISABLED --

<a name="payments">

### 1. payment   
> ``` 0 0 * * * ```
* **Description:** _“At 00:00.”_

</a>

<a name="onair">

### 2. onairs
> ``` * * * * *```
* **Description:** _“At every minute.”_
* **Remarks:** _Disabled onairs... fixed bug -- 150601 Onishi_

</a>

<a name="processlist">

### 3. ProcessList
> ```*/5 * * * *```
* **Description:** _“At every 5th minute.”_
* **Remarks:** _process check_

</a>

<a name="clearfolder">

### 4. clear_ebs_folder
> ``` 0 0,6,12,18 * * * ```
* **Description:** _“At minute 0 past hour 0, 6, 12, and 18.”_

</a>

<a name="clearprocess">

### 5. mysql_clear_process
> ```* * * * *```
* Description: _“At every minute.”_
* Remarks: _clear pending sql_

</a>

<a name="notifysettlement">

### 6. NotifySettlement
> ```0 10 * * * ```
* **Description:** “At 10:00.”
* **Remarks:** _Send settlement email_

</a>

<a name="webrtcinfo">

### 7. LessonOnairWebrtcInformation
> ```0 5 * * 1```
* **Description:** _“At 05:00 on Monday.”_
* **Remarks:** _Delete All Tracks_

</a>

<a name="checkuniquetime">

### 8. CheckUniqueTime
> ```5,35 * * * *```
* **Description:** _“At minute 5 and 35.”_
* **Remarks:** _get active user(s)(NC-2678:)_

</a>

<a name="usersdailyreports">

### 9. UserDailyReports
> ```0 1 * * *``` 
* **Description:** _“At 01:00.”_
* **Remarks:** _users daily report / statistics (NC-2809)_

</a>

<a name="pushnotifsummary">

### 10. PushNotificationSummary
> ```0 */1 * * *```
* **Description:** _“At minute 0 past every hour.”_
* **Remarks:** _push notification Summary (NC-2666)_

</a>

<a name="notifyreserve">

### 11. NotifyReservation
> ``` 25,55 * * * * ```
* **Description:** _“At minute 25 and 55.”_
* **Remarks:** _push notification for upcoming reservation (NC-2705)_

</a>

<a name="checkreplicastatus">

### 12. CheckReplicaStatus
> ``` */1 * * * * ```
* **Description:** _“At every minute.”_
* **Remarks:** _NC-2861_

</a>

<a name="senddailyschedule">

### 13. SendDailySchedule
> ```0 */1 * * *```
* **Description:** _“At minute 0 past every hour.”_
* **Remarks:** _NC-2700_

</a>

<a name="mailwithdrawnuser">

### 14. MailWithdrawnUser

> ```0 12 * * * ```
* **Description:** _“At 12:00.”_
* **Remarks:** _send mail withdrawn 7 days free trial user with no lesson (NC-3066)_

</a>

<a name="recruitlessononair">

### 15. RecruitLessonOnair
> ``` */2 * * * * ```
* **Description:** _“At every 2nd minute.”_
* **Remarks:** _clean any inactive recruit_lesson_onairs (NC-2695)_

</a>

<a name="crondeleteteachermonitoring">

### 16. CronDeleteTeacherMonitoring
> ``` 0 1 * * * ```
* **Description:** _“At 01:00.”_
* **Remarks:** _remove teacher monitored images (NC-3033)_

</a>

<a name="teacherupdatelessoncount">

### 17. TeacherUpdateLessonCount
> ``` 0 * * * * ```
* **Description:** _“At minute 0.”_
* **Remarks:** _update teacher lesson count NC-3826 - updated to every hour (NC-3336-1)_

</a>

<a name="apitxtbookrefreshcache">

### 18. ApiTextbookRefreshCache
> ``` 0 1,12,18 * * *```
* **Description:** _“At minute 0 past hour 1, 12, and 18.”_
* **Remarks:** _10/03/2017 "hotfix_memcache" branch_

</a>

<a name="lessonstatistics">

### 19. LessonStatistics
> ``` 18 7 * * * ```
* **Description:** _“At 07:18.”_
* **Remarks:** _run 7:18am every day send slack lessonstatistics (NC-3196)_

</a>

<a name="irreguserchecker">

### 20. IrregularUserChecker
> ``` 0 10 * * * ```
* **Description:** _“At 10:00.”_
* **Remarks:** _run 10:00am every day send slack Irregular Settlement (NC-1085)_

</a>

<a name="emailfielduser">

### 21. EmailFailedUser 
> ```*/10 1 * * *```
* **Description:** _“At every 10th minute past hour 1.”_
* **Remarks:** _run every 10 minutes at 1:00am - send email failed settlement users_

</a>

<a name="emailfailedworldpayuser">

### 22. EmailFailedWorldpayUser 
> ``` */10 * * * *```
* **Description:** _“At every 10th minute.”_

</a>


<a name="sendhomebasemailmagazin">

### 23. SendHomeBaseMailMagazin 
> ``` */10 * * * * ```
* **Description:** _“At every 10th minute.”_
* **Remarks:** _NC-3819_

</a>

<a name="refreshscheduled">

### 24. RefreshScheduledMailmagaMemcache
> ``` 0 5 * * *``` 
* **Description:** _“At 05:00.”_
* **Remarks:** _refresh memcached cron time from db (NC-4021)_

</a>

<a name="scheduledmailmaga">

### 25. ScheduledMailmaga
> ``` * * * * *```
* **Description:** _“At every minute.”_
* **Remarks:** _check memcache for scheduled mail maga (NC-4021)_

</a>

<a name="csvmailmaga">

### 26. CsvMailmaga 
> ``` */10 * * * *```
* **Description:** _“At every 10th minute.”_
* **Remarks:** _send csv mail maga (NC-4021)_

</a>


<a name="countteacherperminute">

### 27. CountTeacherPerMinute
> ``` * * * * *```
* **Description:** _“At every minute.”_
* **Remarks:** _NC-4060_

</a>

<a name="homebasedsuddenslot">

### 28. HomeBasedSuddenSlotNA
> ``` 0 * * * *```
* **Description:** _“At minute 0.”_
* **Remarks:** _NC-3824_

</a>

<a name="openedslotsettlement">

### 29. OpenedSlotSettlement
> ```*/30 * * * * ```
* **Description:** _“At every 30th minute.”_
* **Remarks:** _NC-4082_

</a>

<a name="workingreport">

### 30. WorkingReport
> ```0 12 * * *```
* **Description:** _“At 12:00.”_
* **Remarks:** _NC-3891_

</a>

<a name="teacherupdatestatusfromprepareother">

### 31. TeacherUpdateStatusFromPrepareOther
> ``` 2 5 * * 1```
* **Description:** _“At 05:02 on Monday.”_
* **Remarks:** _NC-4480_

</a>

<a name="corporateusage">

### 32. CorporateUsage
> ``` 0 0 * * *```
* **Description:** _“At 00:00.”_
* **Remarks:** _run everyday to insert daily Next charge date in every user (NC-4733)_

</a>

<a name="cardauthmembershipstatus">

### 33. CardAuthMembershipStatus
> ```0 10 * * *```
* **Description:** _“At 10:00.”_
* **Remarks:** _card auth users monitoring (NC-4607)_

</a>

<a name="dailyranking">

### 34. DailyRanking
> ``` 0 * * * *```
* **Description:** _“At minute 0.”_
* **Remarks:** _Daily Ranking for teacher (NC-4659)_

</a>

<a name="migratedailyranking">

### 35. MigrateDailyRanking
> ```40 11 27 3 *```
* **Description:** _“At 11:40 on day-of-month 27 in March.”_
* **Remarks:** _migration for monthly rank_

</a>  

<a name="fifteenminotify">

### 36. FifteenMinNotify
> ```15,45 * * * *```
* **Description:** _“At minute 15 and 45.”_
* **Remarks:** _Send notification to teachers 15 minutes before reserved time (NC-4993)_

</a>

<a name="wpayment">

### 37. WPayment
> ``` 0 * * * *```
* **Description:** _“At minute 0.”_
* **Remarks:** _NC-global_

</a>

<a name="wpaymentretry">

### 38. WPaymentRetry
> ``` 0 * 1,6,11,16,21,26,31 * *```
* **Description:** _“At minute 0 on day-of-month 1, 6, 11, 16, 21, 26, and 31.”_
* **Remarks:** _NC-global_

</a>

<a name="scheduledmailmagausers">

### 39. ScheduledMailmagaUsers
> ``` * * * * *```
* **Description:** _“At every minute.”_
* **Remarks:** _Scheduled Users Mail (NC-4467)_

</a>

<a name="refreshscheduledmailmaga">

### 40. RefreshScheduledMailmagaUsersMemcache
> ```0 5 * * * ```
* **Description:** _“At 05:00.”_
* **Remarks:** _refresh memcached cron time from db (NC-4467)_

</a>

<a name="newuserdailyreports">

### 41. NewUserDailyReports
> ``` 5 1 * * * ```
* **Description:** _“At 01:05.”_
* **Remarks:* _users daily report / statistics version 2 (NC-5342)_

</a>

<a name="homebasedsaveleftover">

### 42. HomeBasedSaveLeftOverCoinsToNextCutoff
> ```0 1 2,17 * *```
* **Description:** _“At 01:00 on day-of-month 2 and 17.”_
* **Remarks:** _NC-5259_

</a>

<a name="autodisplayusercomment">

### 43. AutoDisplayUserComment
> ``` 0 1 * * 1```
* **Description:** _“At 01:00 on Monday.”_
* **Remarks:** _auto display >= 4 star comments (NC-5756)_

</a>

<a name="kpiteacher">

### 44. KpiTeacher kpi_teacher
> ``` 5 0 * * * ```
* **Description:** _“At 00:05.”_
* **Remarks:** _KPI Active Teachers (NC-5773)_

</a>

<a name="kpiteachermaterial">

### 45. KpiTeacher kpi_teacher_material
> ```10 0 * * *```
* **Description:** _“At 00:10.”_
* **Remarks:** _KPI Teacher Materials (NC-5773)_

</a>

<a name="checkcardauthuserperday">

### 46. CheckCardAuthUserPerDay
> ``` 0 8 * * * ```
* **Description:** “At 08:00.”
* **Remarks:** _NC-5831_

</a>

<a name="teacherfreetalkfeature">

### 47. TeacherFreetalkFeature
> ```0 1 1 1-12 *```
* **Description:** _“At 01:00 on day-of-month 1 in every month from January through December.”_
* **Remarks:** _NC-5775_

</a>

<a name="systemcheckstatistic">

### 48. SystemCheckStatistic
> ```*/10 * * * * ```
* **Description:** _“At every 10th minute.”_

</a>

<a name="googlebilling">

### 49. GoogleBilling
> ```5 11 * * *```
* **Description:** _“At 11:05.”_
* **Remarks:** _Google translate price(from Google API) post to Slack (NC-5714)_

</a>

<a name="corporatescheduleddeactivation">

### 50. CorporateScheduledDeactivation
> ``` 0 23 * * *```
* **Description:** _“At 23:00.”_
* **Remarks:** _on corporate my page,the system of reserving a stop of account (NC-5954)_

</a>

<a name="arpu">

### 51. Arpu
> ```0 0 1 * * ```
* **Description:** _“At 00:00 on day-of-month 1.”_
* **Remarks:** _(NC-5312) ARPU_ 

</a>

<a name="checkstudentlatecancellation">

### 52. CheckStudentLateCancellation
> ``` 15,45 * * * * ```
* **Description:** _“At minute 15 and 45.”_
* **Remarks:** _Check cancelled lessons with status = 5 (Student Late Cancellations)(NC-5414)_ 

</a>

<a name="cancelledschedulechecker">

### 53. CancelledScheduleChecker
> ``` 15,45 * * * * ```
* **Description:** _“At minute 15 and 45.”_

</a>

<a name="sendformailwithdrawnusers">

### 54. SendMailForWithdrawnUsers
> ``` * * * * * ```
* **Description:** _“At every minute.”_
* **Remarks:** _send re-enroll campaign to withdraw users (NC-3705)_

</a>

<a name="kpiusercallan2">

### 55. KpiUserCallan 2
> ``` 15 0 1 * *```
* **Description:** _“At 00:15 on day-of-month 1.”_
* **Remarks:** _KPI User Callan (NC-5705)_

</a>

<a name="kpiusercallan5">

### 56. KpiUserCallan 5
> ```25 0 1 * *```
* **Description:** _“At 00:25 on day-of-month 1.”_
* **Remarks:** _KPI User Callan for business  (NC-5705)_ 

</a>

<a name="zeussettlementcheck">

### 57. ZuesSettlementCheck
> ``` 30 8 * * *```
* **Description:** _“At 08:30.”_
* **Remarks:** _compare zues settlement with NC settlement (NC-4746)_

</a>

<a name="kpiusercallan6">

### 58. KpiUserCallan 6
> ``` 35 0 1 * *```
* **Description:** _“At 00:35 on day-of-month 1.”_
* **Remarks:** _KPI User Callan for kids (NC-5705)_

</a>

<br />

[Back to TOP](#top)
