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
1. []()
1. []()
1. []()
1. []()
1. []()
1. []()
1. []()

</p></details>

DISABLED

</a>

***

## Cron Schedules 

### 1. UserStats
> ``` 0 1 * * * ```
* **Description:** _“At 01:00.”_

### 2. SendMailMagazin
> ``` */10 * * * *```
* **Description:** _“At every 10th minute.”_

### 3. SendMailLessonSchedule 
> ```25,55 * * * *```
* **Description:** _“At minute 25 and 55.”_

### 4. TeacherRanking 
> ```20 1 1,16 * *```
* **Description:** _“At 01:20 on day-of-month 1 and 16.”_

### 5. WorkingStatus
> ``` 5 * * * * ``` 
* **Description:** _“At minute 5.”_
* **Remarks:** _slack working status monitor_

### 6. LessonOnair 
> ``` */2 * * * * ```
* **Description:** _“At every 2nd minute.”_

### 7. StatusMatch
> ```*/1 * * * *```
* **Description:** _“At every minute.”_

### 8. TeacherFeature
> ```5 6 * * *```
* **Description:** _“At 06:05.”_

### 9. InstructorUptime 1 
> ``` 50 1 * * *```
* **Description:** _“At 01:50.”_

### 10. InstructorUptime 2 
> ```10 2 * * *```
* **Description:** _“At 02:10.”_

### 11. InstructorUptime 3
> ``` 30 2 * * *  ```
* **Description:** _“At 02:30.”_

### 12. InstructorUptime 4
> ``` 50 2 * * *```
* **Description:** _“At 02:50.”_

### 13. HomeTeacherLessonIncentive
> ``` 30 1 * * *``` 
* **Description:** _“At 01:30.”_
* **Remarks:** _Home teacher lesson incentives (NC-3388)_

### 14. TeacherRatingLesson 
> ``` 15 0 * * *```
* **Description:** _“At 00:15.”_
* **Remarks:** _teacher rating for API_

### 15. Payment 
> ```20 0 * * *```
* **Description:** _“At 00:20.”_
* **Remarks:** _zeus payment (151029 Onishi (requested by mr Koyanagi))_

### 16. PaymentRetry
> ```20 1 1,6,11,16,21,26,31 * * ```
* **Description:** _“At 01:20 on day-of-month 1, 6, 11, 16, 21, 26, and 31.”_
* **Remarks:** _auto settlement retry for failed user (NC-1356)_

### 17. PaymentIos
> ``` 43 5,11,17,23 * * *```
* **Description:** _“At minute 43 past hour 5, 11, 17, and 23.”_

### 18. PaymentAndroid
> ```43 0,6,12,18 * * *```
* **Description:** _“At minute 43 past hour 0, 6, 12, and 18.”_

### 19. SalesManagement
> ``` 2 0 * * *```
* **Description:** _“At 00:02.”_

### 20. GlobalSalesManagement
> ``` 2 0 * * *```
* **Description:** _“At 00:02.”_

### 21. TeacherBreaktimeDetail
> ``` 5 1 * * * ```
* **Description:** _“At 01:05.”_
* **Remarks:** _to update yesterday's teacher breaktime that was not stopped properly_

### 22. ClassCancellation
> ``` 0,30 * * * * ```
* **Description:** _“At minute 0 and 30.”_
* **Remarks:** _NC-889_

### 23. DeactivatedUserChecker
> ``` 0 10 * * * ```
* **Description:** _“At 10:00.”_
* **Remarks:** _added checker 2016/1/20_

### 24. Notification
> ``` */5 * * * *```
* **Description:**_“At every 5th minute.”_
* **Remarks:** _to update announcements in notifications_

### 25. UpdateTeacherRatingsLesson
> ``` 15 1 * * * ```
* **Description:** _“At 01:15.”_
* **Remarks:** _Fixes teacher's ratings for API (NC-1346)(16/05/03 onishi )_

***

 ## DISABLED --

### 1. payment   
> ``` 0 0 * * * ```
* **Description:** _“At 00:00.”_

### 2. onairs
> ``` * * * * *```
* **Description:** _“At every minute.”_
* **Remarks:** _Disabled onairs... fixed bug -- 150601 Onishi_

### 3. ProcessList
> ```*/5 * * * *```
* **Description:** _“At every 5th minute.”_
* **Remarks:** _process check_

### 4. clear_ebs_folder
> ``` 0 0,6,12,18 * * * ```
* **Description:** _“At minute 0 past hour 0, 6, 12, and 18.”_

### 5. mysql_clear_process
> ```* * * * *```
* Description: _“At every minute.”_
* Remarks: _clear pending sql_

### 6. NotifySettlement
> ```0 10 * * * ```
* **Description:** “At 10:00.”
* **Remarks:** _Send settlement email_

### 7. LessonOnairWebrtcInformation
> ```0 5 * * 1```
* **Description:** _“At 05:00 on Monday.”_
* **Remarks:** _Delete All Tracks_

### 8. CheckUniqueTime
> ```5,35 * * * *```
* **Description:** _“At minute 5 and 35.”_
* **Remarks:** _get active user(s)(NC-2678:)_

### 9. UserDailyReports
> ```0 1 * * *``` 
* **Description:** _“At 01:00.”_
* **Remarks:** _users daily report / statistics (NC-2809)_

### 10. PushNotificationSummary
> ```0 */1 * * *```
* **Description:** _“At minute 0 past every hour.”_
* **Remarks:** _push notification Summary (NC-2666)_

### 11. NotifyReservation
> ``` 25,55 * * * * ```
* **Description:** _“At minute 25 and 55.”_
* **Remarks:** _push notification for upcoming reservation (NC-2705)_

### 12. CheckReplicaStatus
> ``` */1 * * * * ```
* **Description:** _“At every minute.”_
* **Remarks:** _NC-2861_

### 13. SendDailySchedule
> ```0 */1 * * *```
* **Description:** _“At minute 0 past every hour.”_
* **Remarks:** _NC-2700_

### 14. MailWithdrawnUser
> ```0 12 * * * ```
* **Description:** _“At 12:00.”_
* **Remarks:** _send mail withdrawn 7 days free trial user with no lesson (NC-3066)_

### 15. RecruitLessonOnair
> ``` */2 * * * * ```
* **Description:** _“At every 2nd minute.”_
* **Remarks:** _clean any inactive recruit_lesson_onairs (NC-2695)_

### 16. CronDeleteTeacherMonitoring
> ``` 0 1 * * * ```
* **Description:** _“At 01:00.”_
* **Remarks:** _remove teacher monitored images (NC-3033)_

### 17. TeacherUpdateLessonCount
> ``` 0 * * * * ```
* **Description:** _“At minute 0.”_
* **Remarks:** _update teacher lesson count NC-3826 - updated to every hour (NC-3336-1)_

### 18. ApiTextbookRefreshCache
> ``` 0 1,12,18 * * *```
* **Description:** _“At minute 0 past hour 1, 12, and 18.”_
* **Remarks:** _10/03/2017 "hotfix_memcache" branch_

### 19. LessonStatistics
> ``` 18 7 * * * ```
* **Description:** _“At 07:18.”_
* **Remarks:** _run 7:18am every day send slack lessonstatistics (NC-3196)_

### 20. IrregularUserChecker
> ``` 0 10 * * * ```
* **Description:** _“At 10:00.”_
* **Remarks:** _run 10:00am every day send slack Irregular Settlement (NC-1085)_

### 21. EmailFailedUser 
> ```*/10 1 * * *```
* **Description:** _“At every 10th minute past hour 1.”_
* **Remarks:** _run every 10 minutes at 1:00am - send email failed settlement users_

### 22. EmailFailedWorldpayUser 
> ``` */10 * * * *```
* **Description:** _“At every 10th minute.”_

### 23. SendHomeBaseMailMagazin 
> ``` */10 * * * * ```
* **Description:** _“At every 10th minute.”_
* **Remarks:** _NC-3819_

### 24. RefreshScheduledMailmagaMemcache
> ``` 0 5 * * *``` 
* **Description:** _“At 05:00.”_
* **Remarks:** _refresh memcached cron time from db (NC-4021)_

### 25. ScheduledMailmaga
> ``` * * * * *```
* **Description:** _“At every minute.”_
* **Remarks:** _check memcache for scheduled mail maga (NC-4021)_

### 26. CsvMailmaga 
> ``` */10 * * * *```
* **Description:** _“At every 10th minute.”_
* **Remarks:** _send csv mail maga (NC-4021)_

### 27. CountTeacherPerMinute
> ``` * * * * *```
* **Description:** _“At every minute.”_
* **Remarks:** _NC-4060_

### 28. HomeBasedSuddenSlotNA
> ``` 0 * * * *```
* **Description:** _“At minute 0.”_
* **Remarks:** _NC-3824_

### 29. OpenedSlotSettlement
> ```*/30 * * * * ```
* **Description:** _“At every 30th minute.”_
* **Remarks:** _NC-4082_

### 30. WorkingReport
> ```0 12 * * *```
* **Description:** _“At 12:00.”_
* **Remarks:** _NC-3891_

### 31. TeacherUpdateStatusFromPrepareOther
> ``` 2 5 * * 1```
* **Description:** _“At 05:02 on Monday.”_
* **Remarks:** _NC-4480_

### 32. CorporateUsage
> ``` 0 0 * * *```
* **Description:** _“At 00:00.”_
* **Remarks:** _run everyday to insert daily Next charge date in every user (NC-4733)_

### 33. CardAuthMembershipStatus
> ```0 10 * * *```
* **Description:** _“At 10:00.”_
* **Remarks:** _card auth users monitoring (NC-4607)_

### 34. DailyRanking
> ``` 0 * * * *```
* **Description:** _“At minute 0.”_
* **Remarks:** _Daily Ranking for teacher (NC-4659)_

### 35. MigrateDailyRanking
> ```40 11 27 3 *```
* **Description:** _“At 11:40 on day-of-month 27 in March.”_
* **Remarks:** _migration for monthly rank_
  
### 36. FifteenMinNotify
> ```15,45 * * * *```
* **Description:** _“At minute 15 and 45.”_
* **Remarks:** _Send notification to teachers 15 minutes before reserved time (NC-4993)_

### 37. WPayment
> ``` 0 * * * *```
* **Description:** _“At minute 0.”_
* **Remarks:** _NC-global_

### 38. WPaymentRetry
> ``` 0 * 1,6,11,16,21,26,31 * *```
* **Description:** _“At minute 0 on day-of-month 1, 6, 11, 16, 21, 26, and 31.”_
* **Remarks:** _NC-global_

### 39. ScheduledMailmagaUsers
> ``` * * * * *```
* **Description:** _“At every minute.”_
* **Remarks:** _Scheduled Users Mail (NC-4467)_

### 40. RefreshScheduledMailmagaUsersMemcache
> ```0 5 * * * ```
* **Description:** _“At 05:00.”_
* **Remarks:** _refresh memcached cron time from db (NC-4467)_

### 41. NewUserDailyReports
> ``` 5 1 * * * ```
* **Description:** _“At 01:05.”_
* **Remarks:* _users daily report / statistics version 2 (NC-5342)_

### 42. HomeBasedSaveLeftOverCoinsToNextCutoff
> ```0 1 2,17 * *```
* **Description:** _“At 01:00 on day-of-month 2 and 17.”_
* **Remarks:** _NC-5259_

### 43. AutoDisplayUserComment
> ``` 0 1 * * 1```
* **Description:** _“At 01:00 on Monday.”_
* **Remarks:** _auto display >= 4 star comments (NC-5756)_

### 44. KpiTeacher kpi_teacher
> ``` 5 0 * * * ```
* **Description:** _“At 00:05.”_
* **Remarks:** _KPI Active Teachers (NC-5773)_

### 45. KpiTeacher kpi_teacher_material
> ```10 0 * * *```
* **Description:** _“At 00:10.”_
* **Remarks:** _KPI Teacher Materials (NC-5773)_

### 46. CheckCardAuthUserPerDay
> ``` 0 8 * * * ```
* **Description:** “At 08:00.”
* **Remarks:** _NC-5831_

### 47. TeacherFreetalkFeature
> ```0 1 1 1-12 *```
* **Description:** _“At 01:00 on day-of-month 1 in every month from January through December.”_
* **Remarks:** _NC-5775_

### 48. SystemCheckStatistic
> ```*/10 * * * * ```
* **Description:** _“At every 10th minute.”_

### 49. GoogleBilling
> ```5 11 * * *```
* **Description:** _“At 11:05.”_
* **Remarks:** _Google translate price(from Google API) post to Slack (NC-5714)_

### 50. CorporateScheduledDeactivation
> ``` 0 23 * * *```
* **Description:** _“At 23:00.”_
* **Remarks:** _on corporate my page,the system of reserving a stop of account (NC-5954)_

### 51. Arpu
> ```0 0 1 * * ```
* **Description:** _“At 00:00 on day-of-month 1.”_
* **Remarks:** _(NC-5312) ARPU_ 

### 52. CheckStudentLateCancellation
> ``` 15,45 * * * * ```
* **Description:** _“At minute 15 and 45.”_
* **Remarks:** _Check cancelled lessons with status = 5 (Student Late Cancellations)(NC-5414)_ 

### 53. CancelledScheduleChecker
> ``` 15,45 * * * * ```
* **Description:** _“At minute 15 and 45.”_

### 54. SendMailForWithdrawnUsers
> ``` * * * * * ```
* **Description:** _“At every minute.”_
* **Remarks:** _send re-enroll campaign to withdraw users (NC-3705)_

### 55. KpiUserCallan 2
> ``` 15 0 1 * *```
* **Description:** _“At 00:15 on day-of-month 1.”_
* **Remarks:** _KPI User Callan (NC-5705)_

### 56. KpiUserCallan 5
> ```25 0 1 * *```
* **Description:** _“At 00:25 on day-of-month 1.”_
* **Remarks:** _KPI User Callan for business  (NC-5705)_ 

### 57. ZuesSettlementCheck
> ``` 30 8 * * *```
* **Description:** _“At 08:30.”_
* **Remarks:** _compare zues settlement with NC settlement (NC-4746)_

### 58. KpiUserCallan 6
> ``` 35 0 1 * *```
* **Description:** _“At 00:35 on day-of-month 1.”_
* **Remarks:** _KPI User Callan for kids (NC-5705)_

<br />

[Back to TOP](#top)
