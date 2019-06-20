
# FAVORITE LIST 

This page displays the users favorite teacher/s. Teachers who are like by their students usually have this [this](https://gyazo.com/c41de69a8c0c66d6a7e9bb5c087f2251.png) which have a word Favorite (お気に入り) plus the count of favorites on their profile. 

<br />


***


## No Favorite Teacher/s

- Students who don't have any favorite teacher has this page with a label `"There is no lecturer registered as a favorite."("お気に入りに登録された講師がいません。")` It displays nothing except the default fields. Still, a user can refresh the page. 

![no fave teacher](https://gyazo.com/789cf061d5758145f44b802028223734.png)
> **Controller Name:** `FavoriteController` &nbsp; **Routes:** `/favorite`

<br />

***
***

<br />

## Favorite Teacher/s

- Teacher's lesson status come in [types](https://gyazo.com/c255e53e6a4bc04019468a6b2c194481.png). Notice that every teacher has a colored circle below their photo. This suggests their current lesson status. 
  
  blue circle contains the value `"Lessons available now"("今すぐレッスン可能")` 

  yellow circle contains the value `"In preparation (will return in about 10 minutes)" ("準備中 (10分程度で復帰予定)")`

  red circle contains the value `"Currently importing" ("現在取り込み中")`

<br />

- Depending on the Instructor display format, teacher's profile can be arranged into three (3) different ways. 

_For tile display:_ 

![switch_tile](https://gyazo.com/7dc73dfc46ccaae7d22e2babd778b88c.png)
> **Controller Name:** `FavoriteController` &nbsp; **Routes:** `/favorite`

<br />

_For middle display:_ 

![switch_middle](https://gyazo.com/a36f5159815a667a1dde0372fe5f9dfd.png)
> **Controller Name:** `FavoriteController` &nbsp; **Routes:** `/favorite`

<br />

_For large display:_ 

<img src="https://gyazo.com/50ef5f665500e3b1e24948cdf207fc6a.png" alt="switch_large" width=730 height=550 />

> **Controller Name:** `FavoriteController` &nbsp; **Routes:** `/favorite`


***
