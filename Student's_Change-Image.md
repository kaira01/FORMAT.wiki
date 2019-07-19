## LINKS

1. [Change Image](#change)

   - [Form Validation](#form)

   - [Error Messages](#error)


***

<a name="change">

## 1. Change Image

This will allow users to change their current/ old picture into a new one.  

![change image success](https://gyazo.com/c3382d82799186063bfc47de22c20654.png)

> **Controller Name:** `AccountController/changeImage`

> **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#users) &nbsp; **Column:** `image_url` 

</a>

***

<a name="form">

**Form Validation**

1. **`Image Upload`**
     
    1.1 restrict upload to unacceptable file extensions 

    1.2 allowed image file extensions (gif, jpeg, pjpeg, png)

    1.3 should upload a single file ONLY

    1.4 new image replace the old image 

    1.5 size limit is 5mb (5245329)

1. **`button`**
   
    2.1 Default State: `Enabled`

    2.2 Clickable: `YES`

    2.3 can only be clicked once

    2.4 no shortcut key

    2.5 should open user's local disk drive  

</a>

***

<a name="error">

**Error Messages**

|Conditions|Error Messages|
|:---:|:---:|
|_unacceptable file_|**`<filename>`** cannot be uploaded. Acceptable file types: gif, jpg, png|
|_max limit reaches above 5 mb_|Max limit upload size 5mb.|
|_error occured_|1. Error uploading **`<filename>`**. Please try again. <br /> 2. System error uploading **`<filename>`**. Contact webmaster.|
|_no file selected for the upload_|No file Selected|

</a>

</a>