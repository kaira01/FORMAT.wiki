
***
## LINKS 

<a name="announcements-top">

[1. Normal Announcements](#normal-announcements)

[2. Important Announcements](#important-announcements)

</a>

***

# ANNOUNCEMENTS

Announcements posted by admins can be viewed and clicked by users. Usually, students are alerted every time there is a new announcement. Students can access this page by choosing 'Notice' under the "Other" tab. 

<br />

<a name="normal-announcements">

## Normal Announcements 

- If there are available announcements that are not read by the students yet, the [info circle](https://gyazo.com/47fa3e35390d56a19d8fedfaceb01a0b.png) besides the number of coins will give an indication.

- Clicking the info circle displays a [list of notices](https://gyazo.com/2e71a5ecd789888d6e20283d106d7321.png) in shorter view. This means that only the contents that can accommodate the allotted size will be on display. If the announcement is longer, then the succeeding contents is followed by an ellipsis(...). [Example](https://i.gyazo.com/69ba1a64fc2714456cc7871d3bb94173.png) 

<a name="mark-read">

- All announcement titles will be on news list display and can be :heavy_check_mark: <u>[Mark all read](#mark-read)</u> whenever the user wants. Apparently, only the title and the announcement display date is seen. The full contents can be access by clicking the title. 

</a>

- Announcements are sorted in descending order based on display date. 

![news list](https://gyazo.com/64dbb900880c4084b4edcf7b9c7097e1.png)

> **Controller Name:** `AnnounceController/allRead`

<br />

- In the example below, there are two announcements for the month of JUNE. 

- All announcements have **To the news list** link. This returns the students to the page above where they can choose between announcements. 

- And in order for users to easily navigate one announcement from the other, **forward and next** links are situated below. 

![first announcement](https://i.gyazo.com/3a0b5adddcca2363c9c0e550ad797c40.png)

<br />

<img src="https://gyazo.com/8028730552f147470ab07d4024ead3f9.png" alt="second announce" width=650 />

</a>

<br />

***
> **Controller Name:** `AnnounceController` 

> **Table Name:** [announces](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#announces) &nbsp; **Columns:** `id, title, disp_date`  

> **Table Name:** [notifications_read](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#notif-read) &nbsp; **Columns:** `id, notif_id, notif_type, user_id, seen_flg, read_flg, created, modified, created_ip, modified_ip` 

***
<br />

<a name="important-announcements">

## Important Announcements 

<img src="https://i.gyazo.com/c716e3f683c7fbea32527721849ce0f6.png" alt="important announcements" width=650, height=150 />

</a>

<br />

[Back to TOP](#announcements-top)

***
