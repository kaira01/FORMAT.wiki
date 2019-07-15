***
<a name="back-top">

## LINKS 

1. [Ranking](#ranking)

   - [Form Validation](#form)

   - [tabs](#tabs)

   - [top section](#top)

   - [top 3 teachers](#teachers)

   - [arrows](#arrows)

</a>

***

<a name="ranking">

## 1. Ranking 

This page displays the top 20 teachers who excel within a specific period of aggregation.

> **Controller Name:** `RankingController` 

> **Table Names:** [teacher_rankings](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-%28N-to-Z%29/#teacher-rankings) | [teachers](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-%28N-to-Z%29/#teachers)  &nbsp; **Columns:** `teacher_rankings.start_date, teachers.id, teachers.name, teachers. jp_name, teachers.birthday, teachers.image_url`

![teacher's ranking](https://gyazo.com/078979fd582186fb5d24401aa946880d.png)

</a>

***

<a name="form">

**Form Validation**

1. **`tabs`**
 
    1.1 should display the right display based on the tab's title 

1. **`dropdown`** 

    2.1 should display right result based on selected option 

    2.2 Allow single selection: `YES`

    2.3 Allow Typing: `NO`

    2.4 should have correct scrollbar implementation

1. **`button`**
 
    3.1 Default State: `Enabled`

    3.2 Clickable: `YES`

    3.3 should head to the top page when clicked 

</a>


***

<a name="tabs">

**Tabs**

Each tab presents an information which will be displayed below the rank number. 

- **`User Rating`** - this displays the overall rating of a teacher. [Example](https://gyazo.com/350eb59333ddac87bb4731a3540c81d0.png)

- **`Number of Lessons`** -  this displays the count of lessons performed. [Example](https://gyazo.com/8b0cb9a0a5c212415c396144541cd834.png)

- **`Number of Reservations`** - this displays the count of lesson reservation [Example](https://gyazo.com/26f7d2951a22815a25048ecec3a3e028.png)

</a>

***
<a name="top">

**Top Section**

At this section, teacher's status and a period of aggregation dropdown can be seen. These allow users to determine the current status of teacher and their ranking. 

![top section](https://gyazo.com/3015cbca272cb80cd39ad302da8e98fd.png)

</a>

***

<a name ="teachers">

**Top 3 Teachers**

The highest ranked teachers are distinguishable by the bg-color and the crowns they get. 

![Top Three Teachers](https://gyazo.com/a20adbd662fe6e85414bf3156c9f8b55.png) 

</a>

***

<a name="arrows">

**Arrows**

There are three arrows used to indicate the rank movement of the teachers. _(All arrows for the first month are unconditionally UP)_. 

- **`arrow-up`** - signifies that the teacher ranks higher than previous rank number 

- **`arrow-down`** - signifies that the teacher ranks lower than previous rank number

- **`arrow-right`** - signifies that the teacher's rank stays the same. 

</a>

[Back to TOP](#back-top)

***

