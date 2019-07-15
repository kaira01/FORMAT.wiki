***
```
//still working on form validation 

// re-check conditions 

// re-arrange formats 

```

<a name="top">

## LINKS 

1. [Favorite List](#fave)

   - [No Favorite Teacher/s](#no-fave)

   - [With Favorite Teacher/s](#with-fave)

</a>

***

<a name="fave">

## Favorite List

This page displays the users favorite teacher/s. Teachers who are like by their students usually have [this](https://gyazo.com/c41de69a8c0c66d6a7e9bb5c087f2251.png) which have a word Favorite (お気に入り) plus the count of favorites on their profile.

</a>

***

<a name="no-fave">

### No Favorite Teacher/s

Students who don't have any favorite teacher has this page with a label **`"There is no lecturer registered as a favorite."("お気に入りに登録された講師がいません。")`** 

- page limit is 30 

- Order by OnAirs.status is null, OnAirs.status asc , teachers.last_login_time desc

![no fave teacher](https://gyazo.com/789cf061d5758145f44b802028223734.png)

***

> **Controller Name:** `FavoriteController` &nbsp; **Routes:** `/favorite`

> **Table Name:** [teachers](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#teachers) | [users_favorites](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#users-favorites) | [onair_status_logs](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#onair-status-logs) | [teacher_status](https://github.com/kaira01/FORMAT/wiki/#teacher-status) | [country_codes](https://github.com/kaira01/FORMAT/wiki/#country-codes) | [teacher_ratings_lessons](https://github.com/kaira01/FORMAT/wiki/#teacher-rating-lessons) | [teacher_features](https://github.com/kaira01/FORMAT/wiki/#teacher-features) &nbsp; **Columns:** `teachers.name, teachers.image_url, teachers.jp_name, teachers.lesson_count, teachers.id, teachers.native_speaker_flg, teachers.beginner_teacher_flg, teachers.callan_halfprice_flg, teachers.message_short, users_favorites.user_id, users_favorites.teacher_id, onair_status_logs.status, teacher_status.status, teacher_status.remarks1, teacher_status.remarks2, country_codes.country_name, teacher_ratings_lessons.ratings, teacher_features.suitable_for_children`

</a>

**Form Validation**

1. **`buttons`**
  
   1.1 

1. **`links`**

***

<a name="with-fave">

### With Favorite Teacher/s

Should the student has any favorite lecturer/s, their profiles will be on display on the favorite section. Teacher's lesson status come in [types](https://gyazo.com/c255e53e6a4bc04019468a6b2c194481.png). Notice that every teacher has a colored circle below their photo. This suggests their current lesson status. 
  
- blue circle contains the value **`"Lessons available now"("今すぐレッスン可能")`** 

- yellow circle contains the value **`"In preparation (will return in about 10 minutes)" ("準備中 (10分程度で復帰予定)")`**

- red circle contains the value **`"Currently importing" ("現在取り込み中")`**

Depending on the Instructor display format, teacher's profile can be arranged into three (3) different ways. 

_For tile display:_ 

![switch_tile](https://gyazo.com/7dc73dfc46ccaae7d22e2babd778b88c.png)

_For middle display:_ 

![switch_middle](https://gyazo.com/a36f5159815a667a1dde0372fe5f9dfd.png)

_For large display:_ 

<img src="https://gyazo.com/50ef5f665500e3b1e24948cdf207fc6a.png" alt="switch_large" width=730 height=550 />

</a>

<br />

[Back to TOP](#top)

***
