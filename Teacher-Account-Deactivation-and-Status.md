
***

## LINKS 

1. [Account Deactivation Guidelines](#account)
1. [Teacher's Status](#teacher)

***

<a name="account">

## 1. Account Deactivation Guidelines

**Controller Name:** `GuideController/page` &nbsp; **Route:** `/teacher/guide/orientation/deactivation`

![account deactivation ](https://gyazo.com/92e56989765ee434fdd2b23826fbf124.png)

</a>

*** 

<a name="teacher">

## 2. Teacher's Status

On _ADMIN_, teacher's status come in three(3) types: 

**Controller Name:** `InstructorManageController/detail` &nbsp; **Routes:** `admin/instructor-manage/instructor/*`

![teacher status](https://gyazo.com/3dc652fffe58f6d1697332aaa2cf0617.png)

*** 

**Temporary**

Description: Teachers are still ALLOWED to login and logout of their accounts. But they cannot change their WORK STATUS.  

* teacher can still open a slot 
* teacher profile is still accessible by student on student page
* student can still reserved a slot for the temporary teacher 
* // how will teacher attend a lesson if changing work status is unlikely? 

***

**Member**

Description: Teachers are considered as official teachers and can login their accounts. Members can be a counseling teacher, homebased teacher or an office based teacher. 

***

**Withdrawn**

Description: Withdrawn teachers are not allowed to sign in and will expect to see this error message on teacher's login page.

* on student page, teacher profile remains accessible 

![withdrawn user](https://gyazo.com/786a360e28ca1d25759cdf5024d608a4.png)

</a>
