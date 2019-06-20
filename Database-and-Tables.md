<a name="table-top">

## Database 

Database Name: **`english`**


## Table Names

[1. inquiries](#inquiries)

[2. payments](#payments)

[3. payment transactions](#payment-transactions)

[4. phone sms auth](#phone-sms-auth)

[5. users](#users) 

[6. users deactivation enquates](#users-deactivation-enquates)

[7. users email confirms](#email-confirm)

[8. users registration questions](#registration-quest)

[9. z payment full logs](#z-paymentfull-logs)

[10. z payment succeeded](#zpayment-success)

[11.message board votes](#board-votes)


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
| email |  varchar (100) | user's enrolled email address |
| fail_flg |  int (2) |default value is 0; use to check condition/s   |
| gender |   char (1) | values (1 is male, 2 is female, 3 is other)   |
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
| etc_text |  text | users reason/s for leaving NC |
| user_id|  int (11) | users ID; contains numeric values  |


</a>


***

<a name="zpayment-success">

> **Table_Name:** `z_payment_succeeded`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| clientip |  varchar (10)| user's IP address |


</a>


***

<a name="payments">

> **Table_Name:** `payments`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| user_id|  int (11) | users ID; contains numeric values  |
| form_type| int(11) |  |


</a>


***

<a name="phone-sms-auth">

> **Table_Name:** `phone_sms_auths`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| auth_code |  varchar (64) | phone number authentication code  |
| phone_number |  varchar (64) | users phone number  |


</a>


***

<a name="payment-transactions">

> **Table_Name:** `payment_transactions`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| password | varchar (16) |  |
| payment_id | int (11) |  |
| response_text | text |  |
| status |  char (1)  |   |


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



<a name="board-votes">

> **Table_Name:** `message_board_votes `

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| messageboard_id| int(10)  | |
| vote | char(1)  |  |
| user_id| int(10)  |  |
| created | datetime  |  |

</a>

***

[Back to TOP](#table-top)

