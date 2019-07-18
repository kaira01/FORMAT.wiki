
<a name="table-top">

## Database 

Database Name: **`english`**

## Table Names

- [announces](#announces)

- [continuation_campaign](#continue-campaign)

- [corporates](#corporates)

- [country_codes](#country-codes)

- [entertainer_video_management](#entertainer)

- [inquiries](#inquiries)

- [lesson_words](#lesson-words)

- [message_boards](#message-board)

- [message_board_votes](#board-votes)


</a>


***

## Tables and their Columns

<a name="announces">

> **Table_Name:** `announces`

| Columns |  Data Type |  Description |
|----------|:-------------:|------:|
| disp_date |date| shows the date when the announcement was displayed |
| id| int(11)| contains the announcement id (ex. 94)|
| title| varchar(50)  | main title of the announcement |

</a>

***

<a name="inquiries">

> **Table_Name:** `inquiries`

| Columns |      Data Type |  Description |
|----------|:-------------:|------:|
| admin_id | int(11) | admin's ID; contains numeric values |
| category| char(2) | describes the kind of inquiry that user chooses (ex. about registration's category is 1)  |
| created |datetime  |contains both date and time |
| id | int(11) | auto-increment ; contains numeric values  |
| message | text  | contains user's message  |
| user_id| int(11)  | contains user's identification number (ex. 123) |

</a>

***

<a name="board-votes">

> **Table_Name:** `message_board_votes `

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| messageboard_id| int(10)  | contains the id of the messageboard |
| vote | char(1)  | default is NULL; contains only one numeric value  |

</a>

***

<a name="message-board">

> **Table_Name:** `message_boards`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
|category|varchar(1)  | NOT NULL; default is 9 |
|crawl_flg |tinyint(2) | default is 1 |
|created | datetime  | contains both date and time |
|created_ip|varchar(20)   | contains the IP address of created column |
|id|int(10)| NOT NULL; auto-increment; contains numeric values |
|last_update| datetime  | default is NULL; contains date and time of last update   |
|message |text   | contains random message  |
|modified|datetime   | contains date and time of modification  |
|modified_ip|varchar(20)  | contains the IP address of modified column |
|parent_id |int(10)   | contains numeric values; parent's identification (ex. 123456)  |
|status |char(1)   | default is 1; values (1=show and 0=hide ) |
|user_id |int(10)   | contains user's identification number (ex. 123) |
|views| int(11)  | contains the number of views  |

</a>

***

<a name="continue-campaign">

> **Table_Name:** `continuation_campaign`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
|status|smallint(1)  | values  (0=join but deactivate, 1=join campaign, 2=received bonus, 3=join but failed payment and 4=forced payment but dont give 5000) |
|user_id|int(11)   | contains user's identification number (ex. 123)  |

</a>

***

<a name="corporates">

> **Table_Name:** `corporates`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
|company_name|varchar(200)  | name of the company |
|contact_number|varchar(100)   | contains tellphone/cellphone number |
|email|varchar(100)| enrolled email address |
|memo|text| contains text/ comments or even messages|
|name|varchar(100)|contains a valid name|
|url|varchar(100)|contains a complete and valid url |

</a>

***

<a name="country-codes">

> **Table_Name:** `country_codes`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
|Country_name|varchar(50)| name of a country (ex. Anguilla)|

</a>

***

<a name="entertainer">

> **Table_Name:** `entertainer_video_management`

| Columns| Data Type |  Description |
|----------|:-------------:|------:|
|image_url|text|contains the URL of an image|
|video_entertainer|varchar(50)|contains name of the celebrity entertainer|
|video_id|varchar(50)|contains the identification of a video|
|video_playtime|varchar(20)|contains the length of a video (example: 02:50)|
|video_url|varchar(100)|contains the URL of a video|

</a>

***

<a name="lesson-words">

> **Table_Name:** `lesson_words`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
|meaning|varchar(255)|meaning of the words|
|user_id|int(11)|contains user's identification number (ex. 123)|
|words|varchar(255)|words that are added, updated or deleted by a user|

</a>

<br />

[Back to TOP](#table-top)

***

