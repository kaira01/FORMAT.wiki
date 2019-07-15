***
```
//still lack some screenshots 

// changes in tables have been made > refer to this https://github.com/VJSOL/NativeCamp/blob/master/user/Controller/AnnounceController.php#L25

// include form validation 


```

## LINKS 

<a name="announcements-top">

1.  [Normal Announcements](#normal-announcements)

1.  [Important Announcements](#important-announcements)

</a>

***
<a name="normal-announcements">

## 1. Normal Announcements 

- Either there's a new announcement available or the students haven't read one, the info circle found next to the number of coins will give an indication. [Example](https://gyazo.com/7d21db076b459e4c5dac404399a2cb70.png)

- Clicking the info circle displays a [list of notices](https://gyazo.com/2e71a5ecd789888d6e20283d106d7321.png) in short view.  If the announcement content is longer, it is followed by an ellipsis(...). [Example](https://i.gyazo.com/69ba1a64fc2714456cc7871d3bb94173.png) 

- For unread announcements, titles text style will remain in **bold**. [Example](https://i.gyazo.com/edbfc2df4e0cf4448047e0f6c75636ee.png)

- Announcements are arranged in DESCENDING order based on display date and id. 

- The display limit per page is 10 and individual announcement can be access by clicking the info circle. Doing so will direct the student to the detail of the announcement. 

![news list](https://gyazo.com/3acac05f75013bd6ea02acc770be3d83.png)

> **Controller Name:** `AnnounceController/allRead`


***

- In the example below, there are two announcements for the month of JUNE 2019. 

- All announcements have **To the news list** link. This returns the students to the page above where they can choose any  announcements. 

- And in order for users to easily navigate one announcement from the another, **forward and next** links are situated below. 

![first announcement](https://i.gyazo.com/3a0b5adddcca2363c9c0e550ad797c40.png)


<img src="https://gyazo.com/8028730552f147470ab07d4024ead3f9.png" alt="second announce" width=650 />

</a>


***

> **Controller Name:** `AnnounceController` 

> **Table Name:** [announces](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#announces) &nbsp; **Columns:** `id, title, disp_date`  

> **Table Name:** [notifications_read](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#notif-read) &nbsp; **Columns:** `id, notif_id, notif_type, user_id, seen_flg, read_flg, created, modified, created_ip, modified_ip` 


***

<a name="important-announcements">

## 2. Important Announcements 

- Important announcements are flash at the student's dashboard in which those who are currently login can immediately view them.  

<img src="https://gyazo.com/cae043f9c27a8ddcf924a4f5a75640c0.png " alt="important announcements" width=650, height=150 />

</a>

<br />

[Back to TOP](#announcements-top)

***
