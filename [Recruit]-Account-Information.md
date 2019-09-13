## 5. Account Information 

Recruit teachers register their profile and their information will be stored on Admin. Fields mark with asterisk (*) are REQUIRED. 

**Controller Name:** `RecruitInstructorInformationController` &nbsp; **Route:** `/recruit/account_info`

![recruit account info ](https://gyazo.com/df2500f1511c81aadb8b50e93ca25285.png)
![recruit account info](https://gyazo.com/51c16821d59ea38ca35aa15f56d1934f.png)

<br />

|Possible Scenarios|Expected Output|
|:---:|:---:|
|_ESL Teaching Experience field (years) IS EMPTY_|"years experience must not be empty"|
|_ESL Teaching Experience field (years) NOT BETWEEN 0-99_|"years experience must between 0 to 99 "|
|_ESL Teaching Experience field (months) IS EMPTY_|"months experience must not be empty"|
|_ESL Teaching Experience field (months) NOT BETWEEN 0-11_ |"months experience must between 0 to 11"|
|_Photo field is empty_|"image must not be empty"|
|_Timezone field is empty_|"timezone field is required"|

*** 

### Registration Complete 

Once profile registration is complete and Admin approves, recruit applicant can be a teacher and can now login to the teacher's page **`/teacher`**

**Controller Name:** `RecruitInstructorInformationController/complete` &nbsp; **Route:** `/recruit/registration_complete`

![registration complete](https://gyazo.com/b339c293278455f1ee1cea747df4499f.png) 