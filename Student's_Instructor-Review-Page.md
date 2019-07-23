---

```
> modified
> need a link for the instructor list
```

<a name="top">

## LINKS 

1. [Instructor's Review](#instructor)

   - [Top Section](#section)

</a>

---

## 1. Instructor's Review 

This page displays teachers individual reviews and ratings from students. Student's information is not disclosed, however. Only the reviews, ratings and date can be seen. 

***

**First page:**

**Controller Name:** `InstructorReviewController`  &nbsp; **Routes:** `/waiting/reviews/:tId`

**Condition:** `SQL Query Optimization` &nbsp; **Table Name:** [users_class_evaluations](https://github.com/VJSOL/NativeCamp/wiki/Database-and-Tables-(N-to-Z)#userclass-evaluation) &nbsp; **Columns:** `id, user_comment, created, rate`


***

**Second pages & up :** 

**Controller Name:** `InstructorReviewController`  &nbsp; **Routes:** `/waiting/reviews/:tId/page::page`

***


![instructor review](https://gyazo.com/08eedaaee219127c84a6574b96b884a9.png)

***

<a name="section">

**Top Section**  

![top section](https://gyazo.com/16dd7d955b3abc3a9014c961b6ed2e97.png)

- The line graph found at the right side represent the number of stars with 5 as the HIGHEST and 1 as the LOWEST. It also shows the COUNT OF STUDENTS that rate a particular star. 

- Based on average user rating, the decimal percentage is calculated and displayed at the left side beside the line graph.

```
> link is needed here 

- Blocklisted teachers will redirect the user to the [Instructor List page]() 

```
</a>

[Back to TOP](#top)

*** 

