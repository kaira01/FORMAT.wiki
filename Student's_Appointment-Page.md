
***

<a name="top">

## LINKS

1. [Appointment](#appointment)

   - [Feature](#feature)

   - [Sort Order](#sort-order)

   - [Instructor's Display](#instructor-display)

</a>

***

<a name="appointment">

# 1. APPOINTMENT

This page allows students to reserve/ search teachers by schedule. Unlike with the mypage and waiting page, the appointment search form has date, timezone and necessary reservation coin which will narrow the search results based on inputs. 

### Search Form Behavior 

- Clear search criteria returns the date to default(or the date today) and the timezone to applicable timezones only. So, when the current time period is 4 pm, the counter starts at 4 pm onwards. Earlier slots will be inaccessible. 

- Date Range is within a week. It starts from today's date + 6 days and displays the day of the week plus its corresponding date. 

- Timezone follows a 24H clock format, so the period starts from 0:00 to 23:55. 

- Based on accumulated search criteria, the system displays relevant results and show the count of teachers too. Display result for 'no result' is [this](https://gyazo.com/dee29e96f2bffb1dc728a0755dc66dae.png) 

- 18 is the limit per page  

- Except for **unspecified** and **possible lessons with selected teaching material** radio buttons, the rest of radio buttons on corresponding teaching materials have an extra search feature (Specify a course) and dropdown/s to narrow down search patterns. 

[![Image from Gyazo](https://i.gyazo.com/857df87e8f724b88681c2a87fcd17f54.gif)](https://gyazo.com/857df87e8f724b88681c2a87fcd17f54)


![appointment search page](https://gyazo.com/21c30421b6639e793c3ca19d2dc82c74.png)

> **Controller Name:** `AppointmentController`  &nbsp; **Routes:** `/appointment`

> **Table Name:** &nbsp; **Columns:** 

</a>

<a name="feature">

```
//this section needs further research 
### Feature 

- reservation free - check the red label on instructor's schedule; 

- curran half - callan reservation = 50 coins; change to 0 when the student schedules 

- good at free talk 

- native speaker 

- children accepted for 

```

</a>

<a name="sort-order">

### Sort Order 

There are four values in this dropdown that arrange results based on the set value: 

- **`login order`** - arranges result list in descending order based on the last login time of teacher
 
- **`user evaluation order`** - arranges result list in descending order based on user evaluation rating, with the highest stars first in the queue  

- **`number of lessons`** - arranges result list in descending order based on the number of lessons completed 

- **`ABC order`** - arranges result list in alphabetical order (A-Z)

</a>

<a name="instructor-display">

### Instructor's Display 

This feature controls how users will view the instructor's profile. It comes in three types that will arrange the result list accordingly. 

- **`tile display`** - basically minimizes the view of profile by displaying only the basic display details such as image, name, nickname user rating and country 

- **`middle display`** - a much larger view of profiles with the addition of the teacher's introduction on top of the basic display details 

- **`large display`** - the view is similar with the middle display, except that it enlarges the container's size and contents 

</a>

<br />

[Back to TOP](#top)

*** 


//tables and columns here 

1. pagination 
'fields' => array('count(Teacher.id)', 'Teacher.id', 'Teacher.name', 'Teacher.jp_name', 'Teacher.status', 'Teacher.image_url', 'Teacher.message', 'Teacher.availablereservationCount'),

teachers

1. id (int(11))

2. name (varchar(50))

3. jp_name (varchar(50))

4. status (char(1))

5. image_url (varchar(1024))

6. message (text)

7. Teacher.availablereservationCount is not found 

