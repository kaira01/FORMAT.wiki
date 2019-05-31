

> **Table_Name:** `users`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| admin_flg |  char (1) |  |
| api_token |  varchar (50) |  |
| birthday |    date  |   |
| bonus_coin_flg |   char (1)|   |
| card_company |   int (10)|   |
| charge_flg |  char (1) |  |
| created |  datetime |  |
| deactivation_time |  datetime |  |
| double_check_flg |  int (2)|  |
| email |  varchar (100) |  |
| fail_flg |  int (2) |   |
| gender |   char (1) |   |
| hash |   varchar (50)  |   |
| hash16|  varchar (16) |  |
| id |  int (11) |  |
| last_login_time |   datetime  |   |
| memo |  text |   |
| monthly_payment |  int (11) |   |
| native_language2 |  char (2) |  |
| next_charge_date |  datetime |   |
| nickname|    varchar (50)  |   |
| notify_settlement_email |  varchar (100)|   |
| parent_id |  int (11) |  |
| password |    varchar (255)  |   |
| platform |  int (2) |  |
| settlement_currency_id |  int (11) |  |
| status |  char (1) |  |




***

> **Table_Name:** `z_payment_full_logs`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| cardnumber |  int (16) |  |
| email|   varchar (50)  |   |
| expmm|    int (2)  |   |
| expyy|    int (2)  |   |
| money |   int (10)  |   |
| telno|    int (11)  |   |
| username|   varchar (50)  |   |


***

> **Table_Name:** `payments`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| user_id |  int (11) |  |
| form_type |    int (11)  |   |


***

> **Table_Name:** `country_codes`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| code |  varchar (4) |  |
| country_name |   varchar (50)  |   |


***

> **Table_Name:** `lesson_onairs_logs`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| user_id|  int (11) |  |


***
> **Table_Name:** `users_deactivation_enquates`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| user_id|  int (11) |  |


***

> **Table_Name:** `family_plan_lists`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| parent_id|  int (11) |  |

***

> **Table_Name:** `PhoneSmsAuth`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| phone_number |  varchar (64) |  |



***

> **Table_Name:** `announces`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| contents |  text |  |
| currency_id |  int (11) |  |
| device_display |  tinyint (2) |  |
| disp_date |  date |  |
| end_time |  datetime |  |
| id |  int (11)|  |
| kbn |  char (1)|  |
| language_id |  int (11) |  |
| start_time |  datetime |  |
| status |  char (1)|  |
| title |  varchar(50) |  |


***

> **Table_Name:** `notifications_read`

| Columns|      Data Type |  Description |
|----------|:-------------:|------:|
| id |  int (11) |  |
| created |  datetime |  |
| created_ip |  varchar (20) |  |
| modified|  datetime |  |
| modified_ip |  varchar (20)|  |
| notif_id |  int (11) |  |
| notif_type | int (10)|  |
| read_flg|  char (1)|  |
| seen_flg |  char (1)|  |
| user_id |  int (11) |  |










