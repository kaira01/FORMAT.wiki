***
<a name="top">

## LINKS 


1. [No Favorite Teacher/s](#no-fave)

1. [With Favorite Teacher/s](#with-fave)

   - [Form Validation](#form)

</a>

***

<a name="fave">

## Favorite List

This page displays the users favorite teacher/s. Teachers who are like by their students usually have [this](https://gyazo.com/c41de69a8c0c66d6a7e9bb5c087f2251.png) which have a word Favorite (お気に入り) plus the count of favorites on their profile.

</a>

***

<a name="no-fave">

## 1. No Favorite Teacher/s

Students who don't have any favorite teacher will have this page.  

![no fave teacher](https://gyazo.com/789cf061d5758145f44b802028223734.png)

</a>

***

<a name="with-fave">

## 2. With Favorite Teacher/s

Should the student has any favorite lecturer/s, their profiles will be on display on the favorite section. Teacher's lesson status come in [types](https://gyazo.com/c255e53e6a4bc04019468a6b2c194481.png). Notice that every teacher has a colored circle below their photo. This suggests their current lesson status. 

***

> **Controller Name:** `FavoriteController` &nbsp; **Routes:** `/favorite`

> **Table Name:** [teachers](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-(N-to-Z)#teachers) | [users_favorites](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-(N-to-Z)#users-favorites) | [onair_status_logs](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-(N-to-Z)#onair-status-logs) | [teacher_status](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-(N-to-Z)#teacher-status) | [country_codes](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-(A-to-M)#country-codes) | [teacher_ratings_lessons](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-(N-to-Z)#teacher-rating-lessons) | [teacher_features](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-(N-to-Z)#teacher-features) &nbsp; **Columns:** `teachers.name, teachers.image_url, teachers.jp_name, teachers.lesson_count, teachers.id, teachers.native_speaker_flg, teachers.beginner_teacher_flg, teachers.callan_halfprice_flg, teachers.message_short, users_favorites.user_id, users_favorites.teacher_id, onair_status_logs.status, teacher_status.status, teacher_status.remarks1, teacher_status.remarks2, country_codes.country_name, teacher_ratings_lessons.ratings, teacher_features.suitable_for_children`

***

Depending on the Instructor display format, teacher's profile can be arranged into three (3) different ways. 

_For tile display:_ 

![switch_tile](https://gyazo.com/7dc73dfc46ccaae7d22e2babd778b88c.png)

_For middle display:_ 

![switch_middle](https://gyazo.com/a36f5159815a667a1dde0372fe5f9dfd.png)

_For large display:_ 

<img src="https://gyazo.com/50ef5f665500e3b1e24948cdf207fc6a.png" alt="switch_large" width=730 height=550 />

</a>

***

<a name="form">

**Form Validation**

1. **`button`**
  
   1.1 Default State: `Enabled`

   1.2 Clickable: `YES`

   1.3 should refresh the page every time the user clicks it 

1. **`link`**

   2.1 Allow opening to new tab: `YES`

   2.2 should redirect to the right screen/ URL 

1. **`image`**

   3.1 should contain quality resolution 

   3.2 should be adjusted according to the preferred display 

1. **`pagination`**

   4.1 The maximum number of display per page is 30

   4.2 Clickable: `YES`

   4.3 first button is disabled if currently on First Page  

   4.4 last button is disabled if currently on Last page

   4.5 should have correct implementation of Forward and Next 

   4.6 should have correct record display

   4.7 displays are arranged in descending order based on teachers last login time

</a>

<br />

[Back to TOP](#top)

***
