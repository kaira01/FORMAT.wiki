<a name="table-top">

## Database 

Database Name: **`english`**

## Table Names

- [notifications_read](#notif-read)

- [onair_status_logs](#onair-status-logs)

- [shift_workons](#shift-workons)

- [teachers](#teachers)

- [teacher_features](#teacher-features)

- [teacher_ratings_lessons](#teacher-rating-lessons)

- [teacher_rankings](#teacher-rankings)

- [teacher_status](#teacher-status)

- [users](#users) 

- [users_class_evaluations](#userclass-evaluation)

- [users_deactivation_enquates](#users-deactivation-enquates)

- [users_email_confirms](#email-confirm)

- [users_favorites](#users-favorites)

- [users_registration_questions](#registration-quest)

- [z_payment_full_logs](#z-paymentfull-logs)

</a>


***
<a name="notif-read">

> **Table_Name:** `notifications_read`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
|created|datetime|contains both date and time|
|created_ip|varchar(20)| contains the IP address of created column|
|id|int(11)|NOT NULL; auto-increment; user's member ID (ex. 1234)|
|modified|datetime| contains date and time of modification|
|modified_ip|varchar(20)| contains the IP address of modified column |
|notif_id|int(11)|contains numeric values of notification|
|notif_type|int(10)| value (1=announcements) |
|read_flg|char(1)|values (0=unread and 1=read)|
|seen_flg|char(1)|values (0=not yet seen and 1=seen) |
|user_id|int(11)|contains user's identification number (ex. 123) |

</a>


***

<a name="onair-status-logs">

> **Table_Name:** `onair_status_logs`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
|status|tinyint(2)  | default is NULL; values (1=standby, 2=reserved, 3=lesson)|

</a>

***

<a name="teachers">

> **Table_Name:** `teachers`

| Columns| Data Type |  Description |
|----------|:-------------:|------:|
|beginner_teacher_flg|char(1)|NOT NULL; default value is 0|
|birthday|date|teacher's birthdate (Y-M-D)|
|callan_halfprice_flg|tinyint(2)|NOT NULL; default value is 0|
|counseling_flg|char(1) | default is 0; contains only one numeric value |
| id | int(11) |NOT NULL; auto-increment; contains numeric values |
|image_url|varchar(1024) |contains the url of an image|
|jp_name|varchar(50)| equivalent japanese name|
|lesson_count|int(10)| contains the number of times that lessons are completed|
|message|text|contains messages|
|message_short|varchar(150)| contains a short message|
|name |varchar(50)|default is NULL; contains name of lecturer |
|native_speaker_flg|tinyint(2)| NOT NULL; default is 0|
|status|char(1)| returns a single value that suggests teacher's status |

</a>

***

<a name="teacher-features">

> **Table_Name:** `teacher_features`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
|suitable_for_children|char(1) |default is 0|

</a>

***

<a name="teacher-rating-lessons">

> **Table_Name:** `teacher_ratings_lessons`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
|ratings| decimal(10,2)|contains a numeric value with two decimal places (5.00 as the highest; 1.00 as the lowest)|

</a>

***

<a name="teacher-status">

> **Table_Name:** `teacher_status`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
|remarks1|char(1)|default is NULL; values (1=Lunch break, 2=Toilet break, 3=Meeting, 4=Other)|
|remarks2|varchar(60)|default is NULL; additional remarks (ex. '1hour_not_standby_logout')|
|status|char(1)|default is NULL; values (1=Lesson, 2=Standby, 3=Reserved, 4=Break, 5=login, 6=logout, 7=Problem)|

</a>

***

<a name="users">

> **Table_Name:** `users`

| Columns | Data Type |  Description |
|----------|:-------------:|------:|
|admin_flg|char(1)| default is 0 |
|api_token|varchar(50)| |
| birthday |   date  |registered birthdate of user (y/m/d) |
| birthday_show_flg | tinyint(2) | default is 1; 0=hide and 1=show |
|card_company| int(10)| default is NULL; contains numeric value |
| charge_flg| char(1)  | default is 0; contains only one numeric value  |
|deactivation_time|datetime| contains date and time of deactivation(ex. 2016-04-01 15:35:17)|
|double_check_flg|int(2)| default is 0 |
| email |  varchar(100) | user's enrolled email address |
| fail_flg |  int(2) |default is 0 |
| gender |   char(1) | default is NULL; values (1=male, 2=female, 3=other)   |
| gender_show_flg | tinyint(2) |default is 1; 0=hide and 1=show |
|hash| varchar(50)|default is NULL; |
| hash16|  varchar(16) | NOT NULL |
| id |  int(11) | auto-increment; user's member ID (ex. 1234)  |
| image_url | varchar(1024) | contains the url of the image  |
| memo | text | contains random texts made by users|
|monthly_payment|int(11)| contains the value of the monthly payment (ex. 5950)|
| native_language2 |  char(2) | default is NULL; contains shorten language value (ex. en for English)|
| next_charge_date|  datetime | sets date to the next month after the last charge date  |
| nickname|    varchar(50)  | user's chosen nickname   |
|parent_id| int(11) | contains numeric values; parent's identification (ex. 123456)|
| password | varchar(255)  | user's chosen password   |
| status |  char(1) | user's current status (0=temporary, 1=member and 9=deactivated users) |

</a>

***

<a name="userclass-evaluation">

> **Table_Name:** `users_class_evaluations`

| Columns| Data Type |  Description |
|----------|:-------------:|------:|
|created |datetime | contains both date and time |
| id | int(10) |NOT NULL; auto-increment; contains numeric values  |
|rate|smallint(1)|user's rating ranging from 1-5|
|teacher_id|int(11)|contains the teacher's identification number|
|user_comment |text | contains user's comments/ texts|


</a>

***

<a name="users-deactivation-enquates">

> **Table_Name:** `users_deactivation_enquates`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
|deactivation_time| datetime| contains both date and time of deactivation period|
|deactivation_type|char(1)  |default is 1; |
|etc_text| text| contains texts/ messages|
|membership_type|char(1)| default is NULL; values (1=free, 2=paid, 3=card_auth)|
|user_agent| varchar(255)|default is NULL; user's platform|
|user_id|int(11) |contains user's identification number (ex. 123) |

</a>

***

<a name="email-confirm">

> **Table_Name:** `users_email_confirms`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| id |  int(11) | NOT NULL; auto-increment; contains numeric values  |
|hash|varchar(50)| NOT NULL; contains hash value |
| user_id|  int(11) | contains user's identification number (ex. 123) |

</a>

***

<a name="users-favorites">

> **Table_Name:** `users_favorites`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
|teacher_id| int(11)| contains the teacher's identification number |
|user_id|int(11)  | contains user's identification number (ex. 123) |


</a>

***

<a name="teacher-rankings">

> **Table_Name:** `teacher_rankings`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
|start_date|date|contains the start date of a teacher|


</a>

***

<a name="registration-quest">

> **Table Name:** `users_registration_questions`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| expectation|  text| | contains value on expectation field | 
| reason|  varchar(50)| contains value on reason field    |
| reason_other |  text | contains value on others field for reason |
| source |  char(1) | values (1=SearchEngine, 2=YouTube, 3=WebAds, 4=Facebook, 5=NC Blog, 6=Twitter, 7=Acquaintance, 8=Other) |
| source_other |  text | contains value on others field for source  |
| user_id|  int(10) | contains user's identification number (ex. 123) |

</a>

***

<a name= "z-paymentfull-logs">

> **Table_Name:** `z_payment_full_logs`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| cardnumber |  int(16) | users card number; contains numeric values |
| expmm|    int(2)  | Expiry Month in number (ex. 1 for January)  |
| expyy|    int(2)  | Expiry Year in number (ex. 19 for 2019) |
|ip|varchar(30)| client's IP address|
| money |   int(10)  | NOT NULL; default is 0 |
| telno|    int(11)  |  enrolled tel/cellphone number |

</a>

***

<a name="shift-workons">

> **Table_Name:** `shift_workons`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
|created |datetime| contains both date and time |
|created_ip |varchar(20)|contains the IP address of created column |
|id |int(11)| NOT NULL; auto-increment; contains numeric values |
|lesson_time |datetime|contains date and time of a lesson |
|modified |datetime| contains date and time of modification |
|modified_ip |varchar(20)|contains the IP address of modified column  |
|teacher_id |int(11)|contains the teacher's identification number |


<br />

[Back to TOP](#table-top)

***
