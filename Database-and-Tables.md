<a name="table-top">

## Database 

Database Name: **`english`**


## Table Names

[1. announces](#announces)

[2. inquiries](#inquiries)

[3. notifications read](#notifications-read)

[4. phone sms auth](#phone-sms-auth)

[5. users](#users) 

[6. users deactivation enquates](#users-deactivation-enquates)

[7. users_email_confirms](#email-confirm)

[8. users_registration_questions](#registration-quest)

[9. z payment full logs](#z-paymentfull-logs)

</a>


***

<a name="users">

> **Table_Name:** `users`

| Column |      Data Type |  Description |
|----------|:-------------:|------:|
| admin_flg |  char (1) | default value is 0; use to check condition/s  |
| api_token |  varchar (50) | unique identifiers; used for authentication |
| birthday |    date  |registered birthdate of user (y/m/d)   |
| bonus_coin_flg |   char (1)|default value is 0; use to check condition/s |
| card_company |   int (10)| name of card company provider  |
| charge_flg |  char (1) |default value is 0; use to check condition/s |
| created |  datetime | contains current date and time values |
| deactivation_time |  datetime | contains the date and time of deactivation  |
| double_check_flg |  int (2)| default value is 0; use to check condition/s  |
| email |  varchar (100) | user's enrolled email address (gmail, yahoo, etc.) |
| fail_flg |  int (2) |default value is 0; use to check condition/s   |
| gender |   char (1) | has 3 values (male, female, other)   |
| hash |   varchar (50)  | generates a hash value  |
| hash16|  varchar (16) | returns 16 bits  |
| id |  int (11) | auto-increment; user's member ID (ex. 1234)  |
| last_login_time |   datetime  | sets the login log; contains date & time values  |
| memo |  text | user's memo; contains fixed max size   |
| monthly_payment |  int (11) | contains numeric values; used in condition/s    |
| native_language2 |  char (2) | user's native language |
| next_charge_date |  datetime | sets the datetime value for next month  |
| nickname|    varchar (50)  | user's chosen nickname   |
| notify_settlement_email |  varchar (100)| used in condition/s  |
| parent_id |  int (11) | parent's/representative's ID; contains numeric values  |
| password |    varchar (255)  | user's chosen password   |
| platform |  int (2) | user's device; (0 for PCLP, 1 for SPLP, 2 for iPhoneApp, 3 for AndroidApp) |
| settlement_currency_id |  int (11) | sets ID for settlement currency  |
| status |  char (1) | user's current status (0 for temporary, 1 for member and 9 for deactivated users)   |
| timezone_id|  int(11)| gets the timezone id; returns numeric values   |


</a>


***
<a name="inquiries">

> **Table_Name:** `inquiries`

| Column |      Data Type |  Description |
|----------|:-------------:|------:|
| admin_id | int(11) | admin's ID; contains numeric values |
| category| char(2) | describes the kind of inquiry that user chooses (ex. about registration's category is 1)  |
| created |datetime  | contains current date and time values |
| id | int(11) | auto-increment ; contains numeric values  |
| last_reply_time | datetime  | sets the date and time to the last reply period |
| message | text  | contains user's message  |
| status| char(1) | user's inquiry status; (1 for unread, 2 for incorrespondence and 3 for completed) |
| student_read_flg | int(10)  | default value is 0  |
| user_id| int(11)  | users ID; contains numeric values |

</a>

***
<a name= "z-paymentfull-logs">

> **Table_Name:** `z_payment_full_logs`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| cardnumber |  int (16) | users card number |
| email|   varchar (50)  | user's enrolled email address (gmail, yahoo, etc.)  |
| expmm|    int (2)  | Expiry Month   |
| expyy|    int (2)  | Expiry Year  |
| money |   int (10)  | consists of numeric values  |
| telno|    int (11)  |  enrolled tel/cellphone number |
| username|   varchar (50)  | card holder's name  |

</a>

***
<a name="users-deactivation-enquates">

> **Table_Name:** `users_deactivation_enquates`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| user_id|  int (11) | users ID; contains numeric values  |
| etc_text |  text | users reason/s for leaving NC |


</a>


***
<a name="phone-sms-auth">

> **Table_Name:** `phone_sms_auths`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| phone_number |  varchar (64) | users phone number  |
| auth_code |  varchar (64) | phone number authentication code  |


</a>


***
<a name="announces">

> **Table_Name:** `announces`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| contents |  text | announcement contents; contains fixed max size |
| currency_id |  int (11) | id of currency |
| device_display |  tinyint (2) | values (0 for both, 1 for PC, 2 for app, 3 for ios, 4 for android app ) |
| disp_date |  date | displays dates in descending order  |
| end_time |  datetime | displays date and time in Y-m-d H:i:s format  |
| id |  int (11)| announce id; sorts in descending order  |
| kbn |  char (1)| default value is 0 |
| language_id |  int (11) | contains the language id of a user  |
| start_time |  datetime |  displays date and time in Y-m-d H:i:s format   |
| status |  char (1)| default value is 0 |
| title |  varchar(50) | announcement title  |

</a>

***

<a name="email-confirm">

> **Table_Name:** `users_email_confirms`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| id |  int(11) | |
| user_id|  int (11) |  |
| hash |  varchar (50) | |
| created|  datetime |   |
| modified|  datetime |   |
| created_ip|  varchar(20)|   |
| modified_ip|  varchar(20)| |

</a>

***
<a name="registration-quest">

> **Table_Name:** `users_registration_questions`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| id |  int(11) | |
| user_id|  int (10) |  |
| source |  char (1) | values (1 for SearchEngine, 2 for YouTube, 3 for WebAds, 4 for Facebook, 5 for NC Blog, 6 for Twitter, 7 for Acquaintance, 8 for Other) |
| source_other |  text |   |
| reason|  varchar (50)|   |
| reason_other |  text |   |
| expectation|  text| |
| created |  datetime | |
| created_ip|  varchar (20)| |
| modified |  datetime| |
| modified_ip | varchar (20)| |


</a>

***
<a name="notifications-read">

> **Table_Name:** `notifications_read`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| created |  datetime |contains current date and time values  |
| created_ip |  varchar (20) | contains 'string' characters   |
| id |  int (11) | auto-increment ; contains numeric values   |
| modified|  datetime | contains date and time values  |
| modified_ip |  varchar (20)| contains 'string' characters |
| notif_id |  int (11) |notification ID; contains numeric values |
| notif_type | int (10)| contains numeric values   |
| read_flg|  char (1)| default value is 0; values (0 for unread and 1 for read) |
| seen_flg |  char (1)| default value is 0; values (0 for not yet and 1 for seen)  |
| user_id |  int (11) | users ID; contains numeric values |

</a>

[Back to TOP](#table-top)

