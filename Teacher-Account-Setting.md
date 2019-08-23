```
***
## LINKS 

* 1. ACCOUNT
   * 1.1 office based teachers 
  * 1.2 homebased teachers 
  * 1.3 counselors 
* 2. ADMIN page 
 
***
```

## 1. Account 

Account Menu allows a teacher to modify/ update his or her profile. 
```
* Teacher's Profile on Student's Page will be UPDATED.  
* Admin's Instructor Details will also be UPDATED, except for those that require APPROVAL.  
```
**Controller Name:** `AccountController` 

*** 

### 1.1 Office Based Teachers

_Special Case Scenario:_ 
* Depending on Tutor's Category, [`teaching material selection`](https://gyazo.com/f0f6098062e5b470feeffac78ae55f9e.png) is viewable or not. 

**

_Side Menus:_

* [`Side Menu (Left Side)`](https://gyazo.com/e21e53d88c96f5f6e09a5f7dbfafe026.png)
* [`Side Menu (Right Side)`](https://gyazo.com/a1dbde1ada0cc488fcff4266cd3f5c8e.png)

*** 

![office based teacher](https://gyazo.com/8071d87b80b90549b62a17515f13df54.png)
![office based teacher](https://gyazo.com/a7d4179c4f52132cb893dad0bdd0f76f.png)

*** 

### 1.2 HomeBased Teachers

```
// on AccountController

**Scenarios for Image Upload**

|Scenarios|Possible Outputs|
|:---:|:---:|
|_wrong picture format_|Please upload equal size for this image input form.|
|_error in img filename_|Error uploaded **`<filename>`**. Please try again.|
|_system error_|System error uploading **`<filename>`**. Contact webmaster.|
|_no file selected_| The file was not selected. (ファイルは選択されませんでした。) |
|_invalid file extension_|**`<filename>`** cannot be uploaded. Acceptable file types: gif, jpg, png.|

//check more conditions based on functions and methods

_Side Menus:_

* [`Side Menu (Left Side)`](https://gyazo.com/e2310d5b0d9ce421f99e0dc5279ef0e3.png)
* [`Side Menu (Right Side)`](https://gyazo.com/5f50d1645be72f5e4393067cf7ebd984.png)

```

![homebased](https://gyazo.com/cbf51a876e8b0069bcac777645c6e5b8.png)
![homebased](https://gyazo.com/7a5666af45f2743d1da285c765de4822.png)
![homebased](https://gyazo.com/7eda917a4d89a22f41ea6a86175da818.png)
![homebased video approval ](https://gyazo.com/0f7b3964cc4d2f7c63561a5620f5e5bd.png)

*** 

_Tips and Videos_ 

//include instruction videos (account, sudden lesson and booked lesson) and tips (display dialog box)(https://gyazo.com/6163ec8168dcf1995273a8977b72be50 & https://gyazo.com/7213eb3842670a560c7ec21bfe5294cb)


*** 

//counselor (should be in jap page)

ACCOUNT SETTING 

https://gyazo.com/94249f87cebf113fab2509c1a453f5e3
https://gyazo.com/34e29ad2b5e03662b347ca36c80877c9


|Side Menu (Left)|Side Menu (Right)|
|:---:|:---:|
|![side menu right](https://gyazo.com/b05f58674f79cc6965ec9232ed046829.png)|![side menu left](https://gyazo.com/3bf51e9a4f235e657c0ec9a65d979e47.png)|

***

//admin page
> screenshot
> controller and routes
> conditions, errors and display msgs

