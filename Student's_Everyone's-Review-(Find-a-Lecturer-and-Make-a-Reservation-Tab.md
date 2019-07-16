***
<a name="to-top">

## LINK

1. [Everyone's Review](#everyone-review)

     - [Form Validation](#form)

</a>

***

<a name="everyone-review">

## 1. Everyone's Review 

Students get to view the reviews of teachers, including their individual reviews in everyone's review page. By default, it displays the latest reviews of the current month and year and are arranged in descending order by submission date. 

![everyone's review](https://gyazo.com/c7831e6141bfc1cb57e404dd5a1195da.png)

</a>

***

> **Controller Name:** `ReviewsController`

> **Table Name:** [users_class_evaluations](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-(N-to-Z)#userclass-evaluation) | [teachers](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-(N-to-Z)#teachers) | [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-(N-to-Z)#users) &nbsp; **Columns:** `users_class_evaluations.id, users_class_evaluations.user_comment, users_class_evaluations.created, teachers.id, teachers.name, teachers.image_url, teachers.counseling_flg,users.gender, users.birthday, users.birthday_show_flg, users.gender_show_flg`

***

<a name="form">

**Form Validation**

1. **`button`** 

   1.1 Default State: `Enabled`

   1.2 Clickable: `YES`

   1.3 should perform according to the label description 

1. **`link`** 

   2.1 Allow opening in new tab/ window: `NO`

   2.2 should redirect to the right screen/ URL

1. **`pagination`** 

   3.1 should contain 30 displays per page and additional 10 for 'see' more button 

   3.2 reviews are group according to dates 

1. **`timeline menu`**

   4.1 should display relevant fields according to the chosen year and month 

</a>

<br />

[Back to TOP](#to-top)

***
