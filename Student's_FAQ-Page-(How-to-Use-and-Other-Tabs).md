---

<a name="top">

## LINKS 

1. [FAQ Page](#faq)
    
    - [Form Validation](#form)

</a>

---

<a name="faq">

## 1. FAQ Page 

This page allows students to find several Questions which have photos and videos in addition to the relevant answers.  

> **Controller Name:** `FaqController` 

![faq page](https://gyazo.com/077fcb2a7647605ec080667afa0fd938.png)

***

### Font Size Change 

- allow the users to change the font size of the page (small, medium and big respectively)

***

### Keyword Search 

- Frequently searched keywords contain links that will direct to a specific page. _(For Example: recommended environment)_ Choosing the link displays all related results in a single page. [Example](https://gyazo.com/247827c23b38149f01db1453a4a56966.png)

- For keywords that don't have related data, the search query returns this message. 

![sample only](https://gyazo.com/d8ad8ff9666fb687473046416bab6df2.png)

***

### FAQ Categories 

- There are 9 FAQ categories which make it easier to browse a specific question. 

- Each category has it's own link and include the count of relevant queries next to it. [Example](https://gyazo.com/dfc0984e5b3e9cc9293d498e6aaa21f8.png)

***

### FAQ Details  

- Frequently read FAQ's are the top questions that are accessed many times by users. 

- Each Q & A can be clicked and will open a new page that'll provide a detailed explanation of the question. Photos and instructions are found. [Example](https://gyazo.com/bfb16f982360e29286490b2fc92ee654.png). A button for printing can also be used for having a physical copy of a page portion. 

- To display the list of queries according to specific order, the dropdown function is very helpful. Values include the `'Access number order'` | `'Newest Order'` | `'In order of importance'` 

- Beside the dropdown are two arrows (descending and ascending order). These will arrange the queries according to the number and their update date and time. 

***

### Features

- :arrow_up_small: **To top** button jumps to the page top. 

- :email: **Contact Us** button will send users to **NativeCamp's** [CS Page](https://github.com/kaira01/FORMAT/wiki/Student's_CS-(Inquiry)-Page#inquiries).  

***

### Questionnaire and Feedback 

- the word 'send' will only turn green if the user clicks any of the radio buttons 

![q and f](https://gyazo.com/dba7fabdbf9cd863a7e79ddc73fb246e.png) 

</a>

***

<a name="form">

**Form Validation**

1. **`textbox/ textarea`**

   1.1 Search txtbox maxlength: `200`

   1.2 State: `Editable`

   1.3 Required: `NO`

   1.4 Allow text wrapping on questioner_txt textarea ONLY: `YES`

   1.5 Allow copy-paste of data: `YES`

1. **`button`** 
   
   2.1 Default State: `Enabled`

   2.2 Clickable: `YES`

   2.3 should have correct shortcut (Enter) key implementation 

   2.4 should redirect to the right page/ URL 

1. **`links`** 

   3.1 Allow opening in new tab: `NO`

   3.2 should redirect to the right screen/ URL 

1. **`dropdown`** 

   4.1 Allow single selection ONLY: `YES`

   4.2 should have proper scrollbar implementation 

1. **`radio buttons`** 

   5.1 Required: `YES`

   5.2 Allow un-select: `YES`

   5.3 Allow single selection ONLY: `YES`

</a>

<br />

[Back to TOP](#top)

---








