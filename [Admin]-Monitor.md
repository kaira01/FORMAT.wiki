## Monitor 

Displays the monitor of the teacher or the student, allowing the admins to monitor everything. Get images using teacher monitor ID and arrange in ascending order 

|Condition Errors|Expected Result|
|:---:|:---:|
|_error in student ID_|render message: "Invalid member ID input"|
|_error in teacher ID_|render message: "Instructor ID is invalid"|
|_error in status_|render message: "invalid status"|
|_error in home based flag_|render message: "invalid home_base_flg"|
|_error in network connection (PLDT, Globe, Other)_|render message: "invalid network_connection"|
|_error in page_|render message: "invalid per page"|

*** 

_Teacher Monitor Display:_

**Controller Name:** `TeacherMonitorController` &nbsp; **Routes:** `/admin/teacher-monitor` 

![monitor](https://gyazo.com/065163c117bbfb4956c1a8b35594fa2b.png)
![monitor](https://gyazo.com/061540a5198dbaab25c54c2b5b494d53.png)

*** 

_Student Monitor Display:_

For students monitor display, the order is in ascending order based on student ID

**Controller Name:** `TeacherMonitorController/studentMonitor`

![student monitor display](https://gyazo.com/91ee3f668e0dad1e44d34437a42debc6.png)


*** 

### Monitor History

Displays the monitor history of student and teacher during a particular period. All fields are required. Returns validation errors for empty, invalid and incorrect entries on the fields. 

* Return **"no teacher history"** message if the search queries have no match 
* Return teacher and student monitor if the search queries have match 

```

**Controller Name:** `TeacherMonitorController/history` &nbsp; **Routes:** `/admin/teacher-monitor/history`

![monitor history](https://gyazo.com/98f10cfa78ea1d69a2dd568eafe5fcb7.png)