***
```
//still lack some screenshots 

// changes in tables have been made > refer to this https://github.com/VJSOL/NativeCamp/blob/master/user/Controller/AnnounceController.php#L25

> table name: Filtered Announce 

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

![first announcement](https://i.gyazo.com/3a0b5adddcca2363c9c0e550ad797c40.png)

<img src="https://gyazo.com/8028730552f147470ab07d4024ead3f9.png" alt="second announce" width=650 />

</a>


***

> **Controller Name:** `AnnounceController` 

***

<a name="important-announcements">

## 2. Important Announcements 

- Important announcements are flash at the student's dashboard in which those who are currently login can immediately view them.  

<img src="https://gyazo.com/cae043f9c27a8ddcf924a4f5a75640c0.png " alt="important announcements" width=650, height=150 />

</a>

<br />

[Back to TOP](#announcements-top)

***
