<a name="top">

## Counselor Pages 

1. [List of Members](#list)
1. [User Manage-Member](#usermanage)
1. [User Point Manage](#pointmanage)

</a>

*** 

Render this View after counselor admin successfully logs in the counselor page.  

**Controller Name:** `CounselorController` &nbsp; Routes: `/counselor`

![pages for counselors](https://gyazo.com/7c7ad32efb84c85474f894fc8aad17c1.png)

*** 

<a name="list">

### 1. List of Members 

This is the default view of members search form, but can be updated with user-inputted values that would return specific results. Form validation errors would display for incorrect and invalid entries. 

* Page displays 20 rows per page 
* Results are arranged in DESCENDING ORDER based on Date and Time of Registration <br />

*** 

**Controller Name:** `CounselorUserManageController` &nbsp; **Routes:** `user/counselor/user-manage`

![list of members](https://gyazo.com/d0d0f0cb35ced82fad7cc24602f96e8f.png)

</a>

*** 

<a name="usermanage">

### 2. User Manage-Member 

Counselors can check and update the contents of the users. As long there is no admin modification, counselor admin can update and delete fields except the static ones. 

* Admin made changes before the counselor admin, return **"The content has already been changed and saved by the member or other administrator. Please check the content and make the change again"** flash message. 
* If there are no errors, return **"Updated successfully"** message 

*** 

**Controller Name:** `CounselorUserManageController/detail` &nbsp; **Routes:** `user/counselor/user-manage/member/*`

![update1](https://gyazo.com/72672a1050fa0d5e43a0f6fad6141d29.png)
![update2](https://gyazo.com/e1db26a06ce56857c3424b401c4b8645.png)
![update3](https://gyazo.com/8e962c1cde3edaa34e8402b08bd214aa.png)
![update4](https://gyazo.com/82695a051d4a46c2acdca3658f11f273.png)

</a>

*** 

<a name="pointmanage">

### 3. User Point Manage

Counselor admin can add coins to a specific user. Displays the user ID, nickname and members current coin amount if the user is existing, else display nothing. 

* Return **"Success"** setflash message if the transaction is ok, else return **"Failed"** message. 

**Controller Name:** `CounselorUserManageController/userPointManage` &nbsp; **Routes:** `user/counselor/user-manage/user-point-manage/*`

![point manage](https://gyazo.com/2719b6abf19aaf44592a166c36013679.png)

</a>

<br />

[Back to TOP](#top)
