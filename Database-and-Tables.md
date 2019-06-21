<a name="table-top">

## Database 

Database Name: **`english`**

## Table Names

[announces](#announces)

[continuation_campaign](#continue-campaign)

[corporates](#corporates)

[inquiries](#inquiries)

[message_boards](#message-board)

[message_board_votes](#board-votes)

[notifications_read](#notif-read)

[users](#users) 

[users_deactivation_enquates](#users-deactivation-enquates)

[users_email_confirms](#email-confirm)

[users_registration_questions](#registration-quest)

[z_payment_full_logs](#z-paymentfull-logs)

</a>


***

<br />

## Tables and their Columns

<a name="announces">

> **Table_Name:** `announces`

| Columns |  Data Type |  Description |
|----------|:-------------:|------:|
| disp_date |date| |
| id| int(11)||
| title| varchar(50)  |   |

</a>

***

<a name="users">

> **Table_Name:** `users`

| Columns | Data Type |  Description |
|----------|:-------------:|------:|
|admin_flg|char(1)||
| birthday |   date  |registered birthdate of user (y/m/d)   |
|card_company| int(10)| |
| charge_flg| char(1)  | |
|deactivation_time|datetime||
|double_check_flg|int(2)||
| email |  varchar(100) | user's enrolled email address |
| fail_flg |  int(2) |default value is 0; use to check condition/s   |
| gender |   char(1) | values (1 is male, 2 is female, 3 is other)   |
|hash| varchar(50)||
| hash16|  varchar(16) | returns 16 bits  |
| id |  int(11) | auto-increment; user's member ID (ex. 1234)  |
| image_url | varchar(1024) |  |
| memo | text ||
|monthly_payment|int(11)||
| native_language2 |  char(2) | user's native language |
| next_charge_date|  datetime | |
| nickname|    varchar(50)  | user's chosen nickname   |
|parent_id| int(11) ||
| password | varchar(255)  | user's chosen password   |
| status |  char(1) | user's current status (0 for temporary, 1 for member and 9 for deactivated users)   |

</a>


***
<br />

<a name="inquiries">

> **Table_Name:** `inquiries`

| Columns |      Data Type |  Description |
|----------|:-------------:|------:|
| admin_id | int(11) | admin's ID; contains numeric values |
| category| char(2) | describes the kind of inquiry that user chooses (ex. about registration's category is 1)  |
| created |datetime  | contains current date and time values |
| id | int(11) | auto-increment ; contains numeric values  |
| message | text  | contains user's message  |
| user_id| int(11)  | users ID; contains numeric values |

</a>

***

<br />

<a name= "z-paymentfull-logs">

> **Table_Name:** `z_payment_full_logs`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| cardnumber |  int(16) | users card number |
| expmm|    int(2)  | Expiry Month   |
| expyy|    int(2)  | Expiry Year  |
| money |   int(10)  | consists of numeric values  |
| telno|    int(11)  |  enrolled tel/cellphone number |

</a>

***

<br />

<a name="users-deactivation-enquates">

> **Table_Name:** `users_deactivation_enquates`

| Columns| Data Type |  Description |
|----------|:-------------:|------:|
| etc_text |  text | users reason/s for leaving NC |
|deactivation_time|datetime||
|deactivation_type|char(1)||
|membership_type| char(1)||
|user_agent|varchar(255)||
| user_id|  int(11) | users ID; contains numeric values  |

</a>

***

<br />

<a name="email-confirm">

> **Table_Name:** `users_email_confirms`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| id |  int(11) |  |
|hash|varchar(50)||
| user_id|  int(11) |  |

</a>

***

<br />

<a name="registration-quest">

> **Table_Name:** `users_registration_questions`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| expectation|  text| |
| reason|  varchar(50)|   |
| reason_other |  text |   |
| source |  char(1) | values (1 for SearchEngine, 2 for YouTube, 3 for WebAds, 4 for Facebook, 5 for NC Blog, 6 for Twitter, 7 for Acquaintance, 8 for Other) |
| source_other |  text |   |
| user_id|  int(10) |  |

</a>

***

<br />

<a name="board-votes">

> **Table_Name:** `message_board_votes `

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| messageboard_id| int(10)  | |
| vote | char(1)  |  |

</a>

***

<br />

<a name="message-board">

> **Table_Name:** `message_boards`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
|category|varchar(1)  | |
|crawl_flg |tinyint(2)   |  |
|created | datetime  |  |
|created_ip|varchar(20)   |  |
|id|int(10)|  |
|last_update| datetime  |  |
|message |text   |  |
|modified|datetime   |  |
|modified_ip|varchar(20)   |  |
|parent_id |int(10)   |  |
|status |char(1)   |  |
|user_id |int(10)   |  |
|views| int(11)  |  |

</a>

***

<br />

<a name="continue-campaign">

> **Table_Name:** `continuation_campaign`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
|status|smallint(1)  | |
|user_id|int(11)   |  |

</a>

***

<br />

<a name="corporates">

> **Table_Name:** `corporates`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
|company_name|varchar(200)  | |
|contact_number|varchar(100)   |  |
|email|varchar(100)||
|memo|text||
|name|varchar(100)||
|url|varchar(100)||

</a>

***

<br />

<a name="notif-read">

> **Table_Name:** `notifications_read`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
|created|datetime||
|created_ip|varchar(20)||
|id|int(11)||
|modified|datetime||
|modified_ip|varchar(20)||
|notif_id|int(11)||
|notif_type|int(10)||
|read_flg|char(1)||
|seen_flg|char(1)||
|user_id|int(11)||

</a>

<br />

[Back to TOP](#table-top)


***

