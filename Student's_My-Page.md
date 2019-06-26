
***
<a name="user-top">

## LINKS 

[1. Student's Mypage](#students-page)

 - [Banners](#banners)

 - [Teaching Material Selection](#tms)

 - [Reserve Search](#reserve-search)

 - [Crowded Lesson](#crowded-lesson)

 - [Recommendations (Native Speaker, Japanese Lecturer & NC Environment)](#recommended)

 - [Everyone's Review](#reviews)

 - [NC Square & Orientation Banners](#bottom-banners)


</a>

***

<a name="students-page">

# STUDENT'S MYPAGE

This page displays a lot of things such as the banners, reserve search form, a teacher list arranged alphabetically, recommended native speakers, recommended Japanese lecturer, everyone's reviews, two static banners (NC Square and Orientation) & the recommended environments for users. [Full Page View](https://gyazo.com/b9dec9f1d32ace1666f33034bcc7a367.png)

> **Controller Name:** `MyPageController` &nbsp; **Routes:** `/mypage`

</a>

<br />

<a name="banners">

## Banners 

- Banners are situated at the top of the page below the tabs. All banners can be click and will direct users to a page where a detailed content of the banner is presented. 

- Viewing all banners is possible with the slider, allowing users to navigate to the next and previous display. 

[![Image from Gyazo](https://i.gyazo.com/a9d05ba8bcdcfd20cc1107167ae5b41e.gif)](https://gyazo.com/a9d05ba8bcdcfd20cc1107167ae5b41e)

<br />

</a>

***

<br />

<a name="tms">

## Teaching Materials Selection 

- Changing the teaching material will open a new dialog box which will encourage users to take a diagnostic test to determine the types of materials suited for them. 

- LINKS: [View teaching materials list]() , [With course, teaching materials diagnostics]()

![textbook](https://gyazo.com/5f73f449a7bbe155e86a2e6cded49dc4.png) 


- textbook/recommend_desc

![textbook test](https://gyazo.com/221e6f4b36a41a423da50a90c3e0e79b.png)


</a>

<br />

***

<br />

<a name="reserve-search">

## Reserve Search 

- If the student has any reservation/s, the reservation information will be on display. The page limit is only 2 and having more than 1 reservations showcase a button to navigate through previous and next display. 

- No reservations render only the reserve search form display 

- field conditions 

- explanation of the fields / search result 

- methods > check the controller //this helps figuring out various scenarios but the problem would be the screenshots 

![sample](https://gyazo.com/6ca1b44ea78bc2b69bac974c55769bcf.png)

</a>


***

<br />

<a name="crowded-lesson">

## Crowded Lesson

- A notice sign will be on display which will guide the students that the lessons are full. 

![crowded lesson](https://i.gyazo.com/e6b329728ab014456e5c5569a34f16ff.png)

<br />

- Choosing the crowd calendar opens a Crowd Calendar table that describes the lesson forecast on a particular time period and day. 

- Indications signify the status of a lesson during a particular period and will guide students when to take a lesson and when not to. 

  a. &copy; - signifies that its a preferable time for taking a lesson ? is the sign right? 

  b. o - signifies that lessons are relatively easy to take 

  c. ∆ - signifies that its the time in which lessons are very crowded 

  d. x - signifies that within that period maintenance is ongoing 

- Texts highlighted in 'red' signifies the days of the week while time periods are found on the left side with a 'green' highlight. 


![crowd calendar](https://gyazo.com/1895ee130e6299c73a076971f292799d.png)

> **Controller Name:** `CrowdCalendarController` &nbsp; **Routes:** `/crowd_calendar`

<br />

</a>

***

<br />

<a name="recommended">

## Recommendations 

- This section covers some recommendations that will help students choose the right lecturer, speaker and environment suits for their needs. 

- Profiles of recommended lecturers and speakers are randomly viewed and can be click as well. 

- Page limit ? 

- When downloading the recommended environments, students must initially make sure their devices are compatible and have the latest versions to get the best and smoother UI experience. 

- LINK: [About English Conversation App]()   

- BUTTONS: [App Store](https://gyazo.com/8d2f80cb3fc35bafbbfab0ee92f1415f.png), [Play Store](), [Amazon App Store]()


![Recommended Native Speakers](https://gyazo.com/1db6c07cd9275435658d499ad4dd96d4.png) 

![Recommended Japanese Lecturer](https://gyazo.com/87ee1b5c057a2e929356e59a65b3281e.png)

![Recommended Environment](https://gyazo.com/598e88b2b67cbc6d7c187f61ae129fca.png)


<br />


***

<br />

<a name="reviews">

## Everyone's Reviews

- This section is where users can read the newest reviews about the lecturers. 

- Clicking the **"Everyone's review"** button opens a new page that displays all the reviews done from 2015 to the recent month and year. 

- Learn more of this here >> [Everyone's Review](https://github.com/kaira01/FORMAT/wiki/Student's_Everyone's-Review)

[![Image from Gyazo](https://i.gyazo.com/d9de2278e1e166594cfac58fe4ff6579.gif)](https://gyazo.com/d9de2278e1e166594cfac58fe4ff6579)


<br />


***


<br />

<a name="bottom-banners">

## NC Square and Orientation Banners

- There are two static banners found at the bottom of the page. 

- These two banners are the **NC Square** and the **Orientation**. Each banner can be click and access and will direct users to the respective pages. 

- NC Square banner directs to the [message board](https://github.com/kaira01/FORMAT/wiki/Student's-Message-Board)

- Orientation banner 

![bottom banners](https://gyazo.com/910b913128c86d5eee1d3a6817c3d9d5.png)


<br />

[Back to TOP](#user-top)


***
