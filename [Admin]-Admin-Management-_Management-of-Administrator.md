```
//different admin types display different side menus ; this means that while some are enabled, others are disabled 
//re-check conditions or better yet redo your documentation for better representation of the data

```

## Admin Management/ Management of Administrator

New Admin can be enrolled in **Admin Management/ Management of Administrator**. A list of admins can also be found. 

* Page limit is 50 
* Rows are arranged in Descending Order by Admin ID 
* Return nothing if there are no match fields, else display rows for filtered searches including the count of affected cases. 

***

**Controller Name:** `AdminManageController` &nbsp; **Routes:** `/admin/admin-manage` 

![management of administrator](https://gyazo.com/ee492fdfd70df6ef74fe5e606e804f67.png)

*** 

### Admin Detail 

Allows admin to view and modify details about a specific admin. Any changes made will be stored in Management Activity Logs. 

* Return **"Cannot find a specific management"** flash message if not Admin 
* Display validation errors if there are errors   

**Controller Name:** `AdminManageController/detail` &nbsp; **Routes:** `/admin-manage/detail/*` 

![admin detail](https://gyazo.com/693d6f2b4385178d61fd98da86692f77.png)


*** 

### Admin Edit Complete 

Changes have been made and saved. 

**Controller Name:** `AdminManageController/editComplete` &nbsp; Routes: `/admin/admin-manage/edit-complete` 

![admin edit complete](https://gyazo.com/eeb5d8c1762ed65986b67c49a06b2f88.png)

</a>

*** 

<a name="register">

## 2. Admin Registration

New admin registration can be done in this page. 

* Once data is successfully save, record activity on Management Activity log and redirect to `/admin-manage/register`
* Display validation errors if there are errors on the fields 

*** 

**Controller Name:** `AdminManageController/register` &nbsp; **Routes:** `/admin/admin_manage/register` 

![admin register](https://gyazo.com/6d0d6af8775b5363303a21e9138138ac.png) 

*** 

### Admin Registration Complete 

Registration is saved and completed. 

**Controller Name:** `AdminManageController/registerComplete` &nbsp; Routes: `/admin/admin-manage/register-complete` 

![admin register complete](https://gyazo.com/1e9b435a77c237ef648e1740944bc16f.png)


</a>
