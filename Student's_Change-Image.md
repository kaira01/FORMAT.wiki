## LINKS

1. [Change Image](#change)

   - [Form Validation](#form)

   - [Error Message](#error)


***

<a name="change">

## 1. Change Image

This will allow users to change their current/ old picture into a new one. Acceptable files will be automatically displayed whereas a fail scenario occurs for wrong file formats. 

> **Controller Name:** `AccountController/changeImage`

> **Table Name:** [users](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#users) &nbsp; **Column:** `image_url` 

**Success Scenario**

![change image success](https://gyazo.com/c3382d82799186063bfc47de22c20654.png)

***

**Fail Scenario**

![failed photo upload](https://gyazo.com/0f757e39f58526f59fd063e94c6af932.png)

</a>

***

<a name="form">

**Form Validation**

1. **`Image Upload`**
     
    1.1 restrict upload to unacceptable file extensions 

    1.2 should upload a single file ONLY

    1.3 image can be replaced

    1.4 page only loads once 

1. **`button`**
   
    2.1 Default State: `Enabled`

    2.2 Clickable: `YES`

    2.3 can only be clicked once

    2.4 no shortcut key

    2.5 should open user's local disk drive  

</a>

***

<a name="error">

**Error Message**

|Condition|Error Message|
|:---:|:---:|
|_unacceptable file_|**`<filename.extension>`** cannot be uploaded. Acceptable file types: gif, jpg, png|

</a>

</a>