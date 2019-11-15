<a name="top">

## Family Management

1. [Add Family Member](#add)
1. [Edit Family Member](#edit)
1. [Stop/ Deactivate Family Member](#deactivate)
1. [Resume/Activate Family Member](#resume)
1. [Details of Family Plan](#details)

</a>

*** 

For users under a Family Plan, display the name of the representative and other child members.

* If there is no user information, redirect to / with the error, `missing_user_info`
* Redirect to plan trial page if there is card or membership error with the student 

*** 

**Controller Name:** `FamilyController/mobapp_index` &nbsp; **Routes:** `/mobapp/family` 

![family management index](https://gyazo.com/1bdad545c944cb166d225dca7b8dad46.png)

*** 

<a name="add">

### 1. Add Family Member

Only representatives can add a member. They can choose between adding a member with an existing or a new account. 

* Redirect to change to Premium Plan if user's membership type is Premium Plan [Complimentary]
* Returns `missing_user_info` error user information is empty 

*** 

**Controller Name:** `FamilyController/mobapp_add` &nbsp; **Routes:** `/mobapp/family/add` 

![add family member](https://gyazo.com/5f25b6482b6805444b71c190ca5b4741.png)

*** 

**ADD NEW ACCOUNT** 

Representatives can create a personal account for a new family member. All fields are required before representatives can proceed with the registration. 

* No user info returns `missing_user_info` error 
* If payment data is unsupported, return message: **"Accounts using unsupported currencies cannot be added to the family plan."**

*** 

**Controller Name:** `FamilyController/mobapp_add_new` &nbsp; **Routes:** `/mobapp/family/add_new` 

![add new account](https://gyazo.com/b9f26085e462566a4241fd6fa80bb212.png)

***

**ADD EXISTING ACCOUNT** 

Representatives add family member that already exist. They only need the registered email address and password to start adding the student as their family member. 

* For Premium Plan [Complimentary] users, redirect to change to Premium Plan. 
* No user information returns a `missing_user_info` error 
* Show confirm page if the user is successful on adding an existing member 

```
Representatives cannot add the following members: 
  - Another Representative 
  - Temporary or Withdrawn Users 
  - Existing Family Member
```
*** 
 
**Controller Name:** `FamilyController/mobapp_add_exist` &nbsp; **Routes:** `/mobapp/family/add_exist` 

![add existing member](https://gyazo.com/f5fff767dd79dc0f7ac85fe9ab714c2f.png)

</a>

***  

<a name="edit">

### 2. Edit Family Member

Displays the member's information which can only be updated/ edited by the representative. Show member edit complete page if there are no errors in editing family member info

* If name contains special characters, return message: **"Please enter the representative's name in Japanese or alphabet"**
* Errors in family name returns this message: **"The family name contains characters that cannot be used"**
* If phone number exists, return message: **"This phone number is already in use by another account."**
* Errors in system return this message: **"A system error has occurred, please try again"**

***

**Controller Name:** `FamilyController/mobapp_member_edit` &nbsp; **Routes:** `/mobapp/family/member_edit`

![edit family member](https://gyazo.com/a5c7bdfd7586c0e38fe3729d04a21a4b.png)

</a>

*** 

<a name="deactivate">

### 3. Stop/ Deactivate a Family Member

Only representatives can remove/ deactivate a family member that is a part of their account. Show member deactivation complete page if the member is successfully deactivated from the family plan 

* If there is no user information, return `missing_user_info` error 
* If membership type is Premium Plan [Paid] return message: **"Cannot be removed from the family because you are using a family plan. Please stop the family plan of your family in advance."** 

*** 

**Controller Name:** `FamilyController/mobapp_member_remove` &nbsp; **Routes:** `/mobapp/family/member_remove`

![member deactivate](https://gyazo.com/accaf4e00a58c09baba57883bc642ce7.png)


</a>

***
<a name="resume">

### 4. Activate/ Resume Family Member

Deactivated family member can only be resumed by the representative. Show activate family member complete page if there are no errors while resuming the family member's account 

* If the page has no user information, return error `missing_user_info`
* Errors in system display this message: **"A system error has occurred, please try again"**

*** 

**Controller Name:** `FamilyController/mobapp_member_activate_plan` &nbsp; **Routes:** `/mobapp/family/member_activate_plan` 

![activate family member](https://gyazo.com/d8aa4ab003f12967d367d70d0bb98c8b.png)

</a>

*** 

<a name="details">

### 5. Details of the Family Plan

Shows the family plan campaign which includes an explanation of the basic fees and the steps on family plan application.  

![family plan details](https://gyazo.com/e80de97b7069865ac086282deb0bff7c.png)

</a>

<br />

[Back to TOP](#top)