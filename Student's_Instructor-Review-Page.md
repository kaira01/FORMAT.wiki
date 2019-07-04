# INSTRUCTOR REVIEW 

This page displays the instructor's user rating and reviews from students. 

**For first page:**

![instructor review](https://gyazo.com/1482e090bd2f86f902ca342e00d434d8.png)

> **Controller Name:** `InstructorReviewController`  &nbsp; **Routes:** `/waiting/reviews/:tId`

> **Table Name:** [users_class_evaluations](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables#userclass-evaluation) &nbsp; **Columns:** `id, user_comment, created, rate`

**For second pages & up :** 

> **Controller Name:** `InstructorReviewController`  &nbsp; **Routes:** `/waiting/reviews/:tId/page::page`


### Top Section  

- The line graph found at the right side represent the number of stars ranked from the highest to lowest. It also shows the count of students who rate a particular star. _(See screenshot above for example)_

- Based on average user rating, the decimal percentage is found at the left side beside the line graph. 

### Reviews and Added Feature 

- 10 is the maximum number of reviews per page. 

- Every review has a translate and revert to original text feature for user's convenience. 

- translation didn't work 