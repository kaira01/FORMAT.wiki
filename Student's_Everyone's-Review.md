***
<a name="to-top">

## LINK

1. [Everyone's Review](#everyone-review)

1. [System's Behavior](#systems-behavior)

</a>

***

<a name="everyone-review">

## 1. Everyone's Review 

Students get to view the reviews of teachers, including their individual reviews in everyone's review page. By default, it displays the latest reviews of the current month and year and are arranged in descending order by submission date. Accessing this page can be done in two(2) ways: 

- One is through the students /mypage where it's usually found at the bottom. New reviews are mostly on display. By clicking the **"Everyone's Review"** button, the reviews page will open. 

- Secondly, clicking the 'Everyone's review' under the "Find a lecturer and make a reservation" tab will execute the same process.  

</a>

![everyone's review](https://gyazo.com/c7831e6141bfc1cb57e404dd5a1195da.png)

> **Controller Name:** `ReviewsController`

> **Table Name:** [users_class_evaluations](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#userclass-evaluation) &nbsp; **Columns:** `id, user_comment, created`

> **Table Name:** [teachers](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#teachers) &nbsp; **Columns:** `id, name, image_url, counseling_flg`

> **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#users) &nbsp; **Columns:** `gender, birthday, birthday_show_flg, gender_show_flg`


***

<a name="systems-behavior">

## 2. System's Behavior

- Review information display consist of submission date and time, name of lecturer, counselor, content of review and a translate feature. While lecturers have their names written beside the word 'Lecturer', counselor names are not on display. 

- The maximum number of reviews on display per page is 30. Lesser than that automatically displays everything. [Example](https://i.gyazo.com/943208f9fba7c734b4e32d318d118e49.png)

- If the number of reviews reaches above 30, a **see more** button will be on display just like the picture above. 

- Clicking the button displays 10 more reviews.

- Reviews are group according to dates.  

- Students can figure out who are reviewed since there are labels beside the name. _(For example: Teacher Name Lecturer/講師)_  

- Students name or profile are hidden. Only the submission date and time will be on display. 

- To navigate reviews from previous months or years, this feature will be useful. [Side Bar](https://i.gyazo.com/8d21a6dd8457b2f5c42690a125e24e4c.png) 

- Clicking the **translate(翻訳する)** simply translates the entire review text. Student's can also revert the text by selecting the **revert to original text(原文に戻す)**. Languages are: japanese(jp), korean(ko), thailand(th), english(en)

- Students can also get to know more about the teacher by clicking their image. Doing so opens the teachers profile where related reviews are located at the bottom of the page. An explanation of user rating and the all five-star ratings will be on display. Count of reviews are also found. [Example](https://gyazo.com/1374fa36113c28239866acd8f0c4eac8.png)

- A counselor image is non-clickable, however.

</a>

<br />

[Back to TOP](#to-top)

***
