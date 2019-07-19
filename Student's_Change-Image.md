## 1. Change Image

This will allow users to change their current/ old picture into a new one.  

![change image success](https://gyazo.com/c3382d82799186063bfc47de22c20654.png)

> **Controller Name:** `AccountController/changeImage`

> **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#users) &nbsp; **Column:** `image_url` 

***

**Error Messages**

|Conditions|Error Messages|
|:---:|:---:|
|_unacceptable file_|**`<filename>`** cannot be uploaded. Acceptable file types: gif, jpg, png|
|_max limit reaches above 5 mb_|Max limit upload size 5mb.|
|_error occured_|1. Error uploading **`<filename>`**. Please try again. <br /> 2. System error uploading **`<filename>`**. Contact webmaster.|
|_no file selected for the upload_|No file Selected|

