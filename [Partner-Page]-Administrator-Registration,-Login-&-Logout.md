```
//to be arranged  
```

*** 
## LINKS 

1. [Administrator Registration](#register)
1. [Login](#login)
1. [Logout](#logout)

***
<a name="register">

## 1. Administrator Registration 

Adding a partner administrator follows the same process in adding other admin types. Admin type should be **"Partner Page"** to access the partner pages: 

**Controller Name:** `AdminManageController/register` &nbsp; **Routes:** `/admin/admin_manage/register` 

![registration](https://gyazo.com/27b40a95c683beeea7ba9d24b4367a65.png)


</a>

***

<a name="login">

### 2. Login 

Registered partner admins can login in this page. 

* If the partner admin account is not activated, return error message: "Your account is not yet activated"
* If there is no info on fields or there are errors, return message: "Login ID or password is incorrect"
* include `/partner/teacher-list` for NC-Test and Native Speaker admin only
* include `/partner/pearson-lesson-history` for Pearson. 

*** 

**Controller Name:** `PartnerController/login` &nbsp; **Routes:** `/partner/login` 

![partner login page](https://gyazo.com/a0f216403ed9e97856973e7cafd07c4d.png)

</a>

***

<a name="logout"> 

### 3. Logout 

Logging out of the partner page redirects the partner admin to the login page `/partner/login`

**Controller Name:** `PartnerController/logout` &nbsp; **Routes:** `/partner/logout` 

[![partner logout](https://i.gyazo.com/073d495482cde1ac451fbab898a14d4f.gif)](https://gyazo.com/073d495482cde1ac451fbab898a14d4f)

</a>


```
##partner lesson history 

#https://gyazo.com/2ef3ad9cf322ac8c776d646356b68715
#/partner/lesson-history 

page limit is 20 
arranged in descending order based on start time 

*** 
##teaching material 

#https://gyazo.com/b3a8d659de442d87f7a3861a44df38ff
#/partner/class

page limit: 20
order by ascending order based on textbook category sort and textbook ID 

*** 

##teaching material sub-category

#/partner/class/subcategory-list/* 
#https://gyazo.com/8a4c706a165968a3f93e24ee3ae35bd3

. if there is no subCategoryID, redirect to the previous page /partner/class 
. page limit is 20 
. order by subcategory sort and ID in ascending order 
*** 

##textbook connect list  

#https://gyazo.com/b2b3c3481afac5bd77b037258293d06a
#/partner/class/textbook-connect-list/*

. redirect to /partner/class if there is no subcategoryid
. page limit is 20 
. order by ascending order based on textbook connect


*** 

##teacher list 

#/partner/teacher-list 
# https://gyazo.com/bc12c92a4ba102bf22687e71392b7f69 and https://gyazo.com/b5a540cc65a08b12b057f893e6f43a18 

. page limit is 20
. order by teachers id in descending order
. formvalidation errors for errors in the fields 
. display nothing if there is no teacher id found on the table  ; display only the teachers whose rank id is 12 or 13 


*** 

## Pearson Lesson History

#https://gyazo.com/ef4327f7a3fde7b11670f20b490ce7b6
#/partner/pearson-lesson-history

. page limit is 20 
. arranged in descending order based on start time
. display nothing if there are no results that match the fields, else display the affected rows including the count()

//for .csv downloads 

partner admin should input the password correctly in order to download the csv file 

#https://gyazo.com/c73b112c17b52b9f2df802ef0e25b31d 

*** 

## Lesson History (Sudden)

#https://gyazo.com/750a92a871758c62e546d051009bfdf2
#/partner/lesson-history-sudden 

. page limit is 20 
. order by start time in descending order
. display nothing or form validation errors 

. /user/PartnerLessonHistoryNative/sudden/page < is this the same or different with the route above? 

***

# Lesson History (Booked)

#https://gyazo.com/577c35343fb8d02703a15a404abec5d2 
#/partner/lesson-history-booked 

. page limit is 20 
. order by start time in descending order
. display nothing or form validation errors 

*** 

##Number of Slots

#https://gyazo.com/4b6bbbcfff4ae89044e7ec8e12a56f18
#/partner/numberof-slots 

. default is today's lesson time 
. 'Invalid Date' msg for errors in date
. return affected rows with count 


*** 

##opened slots 

clicking the detail opens a page for the opened slots ; display rows starting from monday to sun from 12 am to 11:30 pm 

. teacher work status is not-editable 

#/partner/numberof-slots/detail/:id/:date
#https://gyazo.com/de8b15b34e41a294da4d6cf8f83b69c4 

*** 

## opened slots (settlement)

. display form validation errors if the teacher's name and/or ID is non-existent. 

#https://gyazo.com/e0f2d46dfe21a8dd32743e5b062ff1bd
#/partner/numberof-slots/settlement_detail/*


*** 

##daily report

#https://gyazo.com/c806168ce2d63265f91c785737da74ca
#/partner/daily-report
#/partner/daily-report/:year/:month
#/partner/daily-report/teacher

for teachers > page limit is 20 order by teachers id in ascending order
 

*** 

##monthly report

displays and sums up the monthly report 

#https://gyazo.com/011769a3ef51b3b729854741736c6051
#/partner/monthly-report
#/partner/monthly-report/:year

*** 

##monthly report teacher 

displays monthly report of teacher 

page limit is 20 
order by teachers id in asc order
display validation errors if there are errors found on the fields ; 

#/partner/report/monthly/teacher/*
#/partner/report/monthly/teacher/:month/:teacher_id
#https://gyazo.com/0c6baffc1df594d0b79827b112153f4a 

*** 

##unit price 

#/partner/unit-price
#/partner/unit-price/:date

https://gyazo.com/42007b98029403f075d58a2530ad42ab 
https://gyazo.com/8aff59e087030a1ebd95ee652a676213
https://gyazo.com/e0b0c1b79e2d69d892da013ac6d2a1db

```

