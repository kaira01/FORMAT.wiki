<a name="top">

## Learning Management 

1. [Learning Status](#learning)
1. [Lesson Info](#info)
1. [Textbook](#textbook)
1. [Self-Study](#selfstudy)

</a>

*** 

<a name="learning">

### 1. Learning Status 

Displays the number of reserved and sudden lessons for this month through a chart. Total number of lessons and the accumulated lesson time is also displayed. 

![learning status](https://gyazo.com/bfce40ca3deed0f1a1bd34956597709d.png)

***

**RECOMMENDED TEXTBOOK** 

Users will be able to determine the right teaching material for them. Course and teaching material diagnosis is designed to determine the best course/ series for the student, especially for beginners. 

* Questions 1 to 3 contains different contents 
* Result depends on the category set on admin Textbook Recommend Course [(example)](https://gyazo.com/9adad5e78b003b174ea660ba75b9e35a.png). Users can redo the diagnosis or view the teaching material 

*** 

![question1](https://gyazo.com/e320f2db5b7b0fd97f09250fbe3ddaf7.png)
![question2](https://gyazo.com/71de6dedc97b53ebdcd8dbd21c7f17df.png)
![question3](https://gyazo.com/9c8d376defeb531e042e367d408a572f.png)

</a>

*** 

<a name="info">

### 2. Lesson Info  

**2.1 RESERVATION LIST**

Should display the values based on dropdown categories: ```reserving, lesson taken, cancelled and all.``` 

* Data are arranged in descending order based on date and time. 
* Show all relevant data in one page based on dropdown selection. Both teacher and textbook is clickable and should redirect user to the right page 

*** 

![reservation list](https://gyazo.com/c83c907a7af7178ae2f5c3ff6d829ba3.png)

*** 

**2.2 LESSON HISTORY**

Displays the students lesson history. If chat log and message are available, enable the link. Redirect to chat log or message when clicked. Only display the star rating (if any)

![lesson history](https://gyazo.com/605fb3c76ec94d482a0d29dc73d2ad27.png)

*** 

**2.3 MESSAGE**

Should display lesson message sent by the teacher. Show `No Message` if there is no message from the teacher or the student does not have a lesson yet. Messages are arranged in descending order based on date and time

![message](https://gyazo.com/6f6a8d4784cb7e6e04595be7a173655f.png)

***  

**2.4 CHAT LOG**

Shows student and teacher chat log history. Should only display the teachers who have chat records with a student. If there are many chat histories with the same teacher, display date and lesson ID at the start of conversation. 

![chat log](https://gyazo.com/1d33fc2dd3c62a4191345b5b077a8e57.png)

*** 

**2.5 REQUEST FOR THE LESSON**

A request for the lesson modal will display before the start of the lesson if it has contents. If there is no lesson request, set the default values to **UNSPECIFIED**. 

* Empty token or user data redirects user to `/mobapp/retrypage`  
* Lesson Request is hidden if the textbook type is Callan or the teacher connect type is a counselor ID

***   

![request for the lesson](https://gyazo.com/3fdd4ae1d309011012f1038fe98b97d6.png)

</a>

*** 

<a name="textbook">

### 3. Textbook 

**3.1 NEXT TIME TEXTBOOK FOR LESSON NOW**  

Students can change the next teaching materials which can served as basis for teachers when sudden lessons are taken. 

![change teaching materials](https://gyazo.com/3d4836ccc1d438fdb9ec142fb3be4f7e.png)

*** 

**3.2 SEE TEXTBOOK** 

Users can view the textbook and textbook detail. Changing the teaching material for the next lesson is also possible. Disable **SET AS NEXT TEXTBOOK** button for textbooks which will require reservation. 

```
* Callan Method
* Callan for Business 
* Callan for Kids 
* Eiken Interviewer Test 
* Counseling
```
* [Filter Search]() displays the count of affected textbooks that match the search query 
* Should open the textbook details when student chooses a textbook 

*** 

![see textbook](https://gyazo.com/40dfc7a3ccf67e532a8f98868236b828.png)

*** 

**3.3 PURCHASE TEXTBOOK**

Students can purchase paperback or ebook textbooks. see [purchase textbook]() for more details. 

</a>

*** 

<a name="selfstudy">

### 4. Self-study contents 

**4.1 READ • LISTEN**

Provides views and description of the English fluent project. The view is the same with PC platform EXCEPT that the screenshots in HOW TO USE TAB are for apps 

![read • listen](https://gyazo.com/8643cc8008d65fb448e5fd5d5d811d27.png)

*** 

**4.2 MEMO**

Users can add, update and delete a memo. Memos can be manually added or can be saved during lesson. Data are arranged in descending order based on date and time.  

![memo](https://gyazo.com/9511e6ead57b943498e076f9f844ec29.png)

*** 

**4.3 VOCABULARY BOOK** 

Users can add, update and delete vocabulary words and their descriptions. Arrange vocabulary words in descending order based on word.  

![vocabulary book](https://gyazo.com/9ec6a2e7d661f7dc84e98a1b0a671919.png)

</a>

<br />

[Back to TOP](#top)