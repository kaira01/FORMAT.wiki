## Reservation List 

Displays a list of current/ ongoing reservations. Using the search form allows the counselor admin to retrieve filtered results based on inputted values. 

* Default display would be today's lesson (current lesson)
* Rows are arranged in Descending order based on Reservation Time 
* Changes performed in counselor page would also reflect on the Admin side

*** 

**Controller Name:** `CounselorAppointmentInformationController` &nbsp; **Routes:** `/user/counselor/appointment-information`

![reservation list](https://gyazo.com/b758f1138d16e9b6580ac3bfadbfef06.png)

*** 

### Cancel a Reservation

Cancelling the reservation opens the Instructor Attendance. Counselor admin can still modify the teacher slots by turning them ON and OFF. 

![cancel remarks](https://gyazo.com/fb606139a4af963dba6c588b05b00eea.png)

***

* Schedule period starts within a one(1) week range, from Monday to Sunday
* If there are any reservation for the day, the students name would reflect on the reserved slot/s 
* Counselor admins cannot used the search function. 

**Controller Name:** `CounselorInstructorAttendanceController` &nbsp; **Routes:** `/user/counselor/InstructorAttendance`

![cancelslot](https://gyazo.com/3cd29e7904df840f7f2ba5adb01029ef.png)
![cancelslot](https://gyazo.com/da2733c8996d1badf782e47c11473504.png)
![cancelslot](https://gyazo.com/0b4e52eaa668407eed81ad1c4709cd47.png)

