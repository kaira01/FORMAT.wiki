## VOCABULARY BOOK

Allows users to add, update and delete words and their corresponding meanings  

![vocabulary book](https://gyazo.com/e3d7d0e93dbacb49e6ec7f0cfc242d63.png) 

> **Controller Name:** `VocabularyController` &nbsp; **Routes:** `/vocabulary`

> **Table Name:** [lesson_words](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables-%28A-to-M%29/#lesson-words) &nbsp; **Columns:** `user_id, words, meaning`


### Field Conditions 

|Conditions|Display Messages|
|:---:|:---:|
|_empty fields_|"english.fdc-inc.com says Please enter a word" ("english.fdc-inc.com says 単語を入力してください。")|
|_duplicate data_|"english.fdc-inc.com says The word is already registered." ("english.fdc-inc.com says その単語は既に登録されています。)|
|_deleting a word and its meaning_|"english.fdc-inc.com says Are you sure you want to delete it?" ("english.fdc-inc.com says 本当に削除してよろしいですか？" |

### Functionalities 

- page limit is 5 

- words are arranged in ascending order  

- **update** button can only update the meaning of the words 
 