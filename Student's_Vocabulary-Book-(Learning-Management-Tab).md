## Vocabulary Book 

Allows users to **`register`**, **`update`** and **`delete`** words and their corresponding meanings  

![vocabulary book](https://gyazo.com/e3d7d0e93dbacb49e6ec7f0cfc242d63.png) 

> **Controller Name:** `VocabularyController` &nbsp; **Routes:** `/vocabulary`

> **Table Name:** [lesson_words](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-%28A-to-M%29/#lesson-words) &nbsp; **Columns:** `user_id, words, meaning`

**Field Conditions** 

|Conditions|Display Messages|
|:---:|:---:|
|_empty fields_|"english.fdc-inc.com says Please enter a word" ("english.fdc-inc.com says 単語を入力してください。")|
|_empty meaning field_|"english.fdc-inc.com says Please enter the meaning of the word." ("english.fdc-inc.com says 単語の意味を入力してください。")|
|_duplicate data_|"english.fdc-inc.com says The word is already registered." ("english.fdc-inc.com says その単語は既に登録されています。)|
|_deleting a word and its meaning_|"english.fdc-inc.com says Are you sure you want to delete it?" ("english.fdc-inc.com says 本当に削除してよろしいですか？" |


**Functionalities** 

- page limit is 5 

- words are arranged and displayed in ascending order  
 
***

### Adding a Word 

**`Registration`** button is used for registering a word. Should there are no errors, the words + meanings will be displayed in the vocabulary list 

![add word](https://gyazo.com/bfa680f3ec6a336c7a64f1a142a3f48a.png)

***

### Updating a Word 

Updates the meaning of a word 

[![update word](https://i.gyazo.com/7df8f07a851ea4544d687247905e9255.gif)](https://gyazo.com/7df8f07a851ea4544d687247905e9255)

***

### Deleting a Word 

Choosing **`delete`** removes the word on the vocabulary list 



