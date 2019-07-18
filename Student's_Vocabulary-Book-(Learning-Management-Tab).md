
***

## LINKS 

1. [Form Validation](#form)

1. [Error Messages](#error)

***

## Vocabulary Book 

Allows users to **`register`**, **`update`** and **`delete`** words and their corresponding meanings  

![vocabulary book](https://gyazo.com/e3d7d0e93dbacb49e6ec7f0cfc242d63.png) 

> **Controller Name:** `VocabularyController` &nbsp; **Routes:** `/vocabulary`

> **Table Name:** [lesson_words](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-%28A-to-M%29/#lesson-words) &nbsp; **Columns:** `user_id, words, meaning`

***

<a name="form">

**Form Validation**

1. **`textboxes`** 
  
   1.1 Required: `YES`

   1.2 State: `Editable`

   1.3 Allow copy-paste of data: `YES`
  
   1.4 Allow numbers, letters and symbols: `YES`

1. **`buttons`** 
   
   2.1 Default State: `Enabled`

   2.2 Clickable: `YES`

   2.3 should perform according to text description

   2.4 should not create duplicate entries/ records 
    
1. **`pagination`**

   3.1 page limit is 5 

   3.2 Words are alphabetically arranged in ascending ORDER

</a>

***
<a name="error">

**Error Messages** 

|Conditions|Error Messages|
|:---:|:---:|
|_empty word field_|"english.fdc-inc.com says Please enter a word" ("english.fdc-inc.com says 単語を入力してください。")|
|_empty meaning field_|"english.fdc-inc.com says Please enter the meaning of the word." ("english.fdc-inc.com says 単語の意味を入力してください。")|
|_duplicate data_|"english.fdc-inc.com says The word is already registered." ("english.fdc-inc.com says その単語は既に登録されています。")|
|_deleting a word and its meaning_|"english.fdc-inc.com says Are you sure you want to delete it?" ("english.fdc-inc.com says 本当に削除してよろしいですか？") |
|_field has a combination of special characters_|"english.fdc-inc.com says Please enter in the alphabet." ("english.fdc-inc.com says アルファベットで入力して下さい。")|

</a>
