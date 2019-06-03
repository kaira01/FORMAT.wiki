## Table Names

[announces](#announces)

[country codes](#country-codes)

[lesson onairs logs](#lesson-onairs-logs)

[notifications read](#notifications-read)

[payments](#payments)

[phone sms auth](#phone-sms-auth)

[users](#users) 

[users deactivation enquates](#users-deactivation-enquates)

[z payment full logs](#z-paymentfull-logs)



***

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
| email |  varchar (100) | enrolled email address (gmail, yahoo, etc.) |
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
<a name= "z-paymentfull-logs">

> **Table_Name:** `z_payment_full_logs`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| cardnumber |  int (16) | users card number |
| email|   varchar (50)  | email address of the user  |
| expmm|    int (2)  | Expiry Month   |
| expyy|    int (2)  | Expiry Year  |
| money |   int (10)  | consists of numeric values  |
| telno|    int (11)  |  enrolled tel/cellphone number |
| username|   varchar (50)  | card holder's name  |

</a>

***

<a name= "payments">

> **Table_Name:** `payments`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| user_id |  int (11) | users ID; contains numeric values  |
| form_type |    int (11)  | used in condition/s   |

</a>

***
<a name="country-codes">

> **Table_Name:** `country_codes`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| code |  varchar (4) | country code (ex. AF for Afghanistan )|
| country_name |   varchar (50)  | name of chosen country  |


</a>

***

<a name= "lesson-onairs-logs">

> **Table_Name:** `lesson_onairs_logs`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| user_id|  int (11) | users ID; contains numeric values  |

</a>


***
<a name="users-deactivation-enquates">

> **Table_Name:** `users_deactivation_enquates`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| user_id|  int (11) | users ID; contains numeric values  |

</a>

***

<a name= "family-plan-lists">

> **Table_Name:** `family_plan_lists`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| parent_id|  int (11) | parent's/representative's ID; contains numeric values   |

</a>

***
<a name="phone-sms-auth">

> **Table_Name:** `PhoneSmsAuth`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| phone_number |  varchar (64) | consists of numeric values  |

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
<a name="notifications-read">

> **Table_Name:** `notifications_read`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| created |  datetime |contains date and time values  |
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


