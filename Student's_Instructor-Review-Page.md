***

## LINK

[Form Validation](#form)

***

## Instructor's Review 

This page displays the reviews and ratings from students. Student's information is not disclosed, however. Only the reviews, ratings and date can be seen. 

![instructor review](https://gyazo.com/08eedaaee219127c84a6574b96b884a9.png)

**For first page:**

> **Controller Name:** `InstructorReviewController`  &nbsp; **Routes:** `/waiting/reviews/:tId`

> **Table Name:** [users_class_evaluations](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-(N-to-Z)#userclass-evaluation) &nbsp; **Columns:** `id, user_comment, created, rate`

**For second pages & up :** 

> **Controller Name:** `InstructorReviewController`  &nbsp; **Routes:** `/waiting/reviews/:tId/page::page`

***

<a name="form">

**Form Validation**

1. **`link`** 
   
    1.1 Allow opening to new tab/ window: `NO`

    1.2 should perform according to the label description (ex. translate and revert to original text)

1. **`pagination`**

    2.1 10 per page is the maximum number of display

    2.2 should have correct implementation of next and forward page 

    2.3 forward button is disabled if currently on forward page

    2.4 next button is disabled if currently on next page 

***

**Top Section**  

![top section](https://gyazo.com/16dd7d955b3abc3a9014c961b6ed2e97.png)

- The line graph found at the right side represent the number of stars with 5 as the highest and 1 as the lowest. It also shows the count of students that rate a particular star. _(See screenshot above for example)_

- Based on average user rating, the decimal percentage is calculated and displayed at the left side beside the line graph.

</a>

***