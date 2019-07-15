```

//still working 

//lack display results 

//conditions

//add form validation 

```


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

![appointment search page](https://gyazo.com/21c30421b6639e793c3ca19d2dc82c74.png)

> **Controller Name:** `ReserveSearchController`  &nbsp; **Routes:** `/appointment`

> **Table Name:** [teachers](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables#teachers) &nbsp; **Columns:** `id, name, jp_name, status, image_url, message` 

### Search Form 

- **`Clear search criteria`** returns the date to default(or current date) and the timezone to applicable timezones only. So, when the current time period is 4 pm, the counter starts at 4 pm onwards. Earlier slots will be inaccessible. 

- Date Range is within a week. It starts from today's date + 6 days and displays the day of the week plus its corresponding date. 

- Timezone follows a 24H clock format, so the period starts from 0:00 to 23:55. 

- Based on accumulated search criteria, the system displays relevant results and show the count of teachers too. Display result for 'no result' is [this](https://gyazo.com/dee29e96f2bffb1dc728a0755dc66dae.png) 

- 18 is the limit per page  

- Except for **unspecified** and **possible lessons with selected teaching material** radio buttons, the rest of radio buttons on corresponding teaching materials have an extra search feature (Specify a course) and dropdown/s to narrow down search patterns. 

[![Image from Gyazo](https://i.gyazo.com/857df87e8f724b88681c2a87fcd17f54.gif)](https://gyazo.com/857df87e8f724b88681c2a87fcd17f54)


</a>


***

<a name="feature">

### Feature 


- reservation free - check the red label on instructor's schedule 

- curran half - callan reservation = 50 coins; change to 0 when the student schedules 

- good at free talk - It is a free talk lesson with the lecturer. This is a recommended lesson for advanced users who want to talk freely with the instructor and want to freely design the lesson content (there is no teaching material) [Reference](https://gyazo.com/9fac5fa452d70fd28037e16ebe625b62.png)

- native speaker - Selecting this criterion suggests that the student wants a native speaker 

- children accepted for - this signifies that the teacher accepts children 


***


</a>

<a name="sort-order">

### Sort Order 

There are four values in this dropdown that arrange results based on the set value: 

- **`login order`** - arranges result list in descending order based on the last login time of teacher
 
- **`user evaluation order`** - arranges result list in descending order based on user evaluation rating, with the highest stars first in the queue  

- **`number of lessons`** - arranges result list in descending order based on the number of lessons completed 

- **`ABC order`** - arranges result list in alphabetical order (A-Z)

</a>


***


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

