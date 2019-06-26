
***
## LINKS 

<a name="announcements-top">

[1. Announcements](#announcements)

- [Normal Announcements](#normal-announcements)

- [Important Announcements](#important-announcements)

</a>

***

<a name="announcemnts">

# ANNOUNCEMENTS

All the announcements posted by admins can be viewed and read by users. Usually, students are alerted every time there is a new announcement just like when they receive a reply from a submitted question. Students can access this page by choosing 'Notice' under the "Other" tab. 

<br />

</a>

<a name="normal-announcements">

## Normal Announcements 

- Either there's a new announcement available or the students haven't read one, the [info circle](https://gyazo.com/47fa3e35390d56a19d8fedfaceb01a0b.png) found next to the number of coins will give an indication. [Example](https://gyazo.com/7d21db076b459e4c5dac404399a2cb70.png)

- Clicking the info circle displays a [list of notices](https://gyazo.com/2e71a5ecd789888d6e20283d106d7321.png) in shorter view. This means that only the contents that can accommodate the allotted size will be on display. If the announcement is longer, then the succeeding contents is followed by an ellipsis(...). [Example](https://i.gyazo.com/69ba1a64fc2714456cc7871d3bb94173.png) 

- For unread announcements, titles text style will remain in **bold**. [Example](https://i.gyazo.com/edbfc2df4e0cf4448047e0f6c75636ee.png)

- All announcement titles will be on news list display and can be :heavy_check_mark: Mark all read whenever the user wants. This sets the title text style in regular. 

- Only the title and the announcement display date is seen. The full contents can be access by clicking the title. 

- Announcements are arranged in descending order based on display date and id. 

- The display limit per page is 10 and individual announcement can be access by clicking the info circle. Doing so will direct the student to the detail of the announcement. 

![news list](https://gyazo.com/64dbb900880c4084b4edcf7b9c7097e1.png)

> **Controller Name:** `AnnounceController/allRead`

<br />

***

- In the example below, there are two announcements for the month of JUNE 2019. 

- All announcements have **To the news list** link. This returns the students to the page above where they can choose any  announcements. 

- And in order for users to easily navigate one announcement from the another, **forward and next** links are situated below. 

![first announcement](https://i.gyazo.com/3a0b5adddcca2363c9c0e550ad797c40.png)

<br />

<img src="https://gyazo.com/8028730552f147470ab07d4024ead3f9.png" alt="second announce" width=650 />

</a>

<br />

***
<br />

> **Controller Name:** `AnnounceController` 

> **Table Name:** [announces](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#announces) &nbsp; **Columns:** `id, title, disp_date`  

> **Table Name:** [notifications_read](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#notif-read) &nbsp; **Columns:** `id, notif_id, notif_type, user_id, seen_flg, read_flg, created, modified, created_ip, modified_ip` 

<br />

***
***

<br />

<a name="important-announcements">

## Important Announcements 

- Important announcements are flash at the student's mypage in which those who are currently login can immediately view them.  

<img src="https://i.gyazo.com/c716e3f683c7fbea32527721849ce0f6.png" alt="important announcements" width=650, height=150 />

</a>

<br />

[Back to TOP](#announcements-top)

***
