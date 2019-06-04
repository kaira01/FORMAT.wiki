***
***

# STUDENT'S LOGIN

<a name="main-login">

## a. Main Login

This is the main login page which will ask a user for a valid mail address and password before an entry to **NC**. Same with the registration page, there are certain conditions to meet first.

![login page](https://i.gyazo.com/55c90413139eee2babaeb59032569760.png)

<br>

> **Controller Name:** `LoginController`

> **Routes:** `/login`

>  [Table ](https://github.com/kaira01/FORMAT/wiki/Tables#users)

           
<br>

_<li>The following displays the important conditions which will allow the users to gain access on their account.</li>_ 

| Mail address Conditions  |   Display Messages |
|---	|---	|
|_address is empty_ | "Please fill out this field." |
|_address is incomplete /inexisting /wrong format_ |"There is an error in the email address or password") |

| Password Conditions  |   Display Messages |
|---	|---	|
|_password is empty_ | "Please fill out this field." |
|_password is wrong / incorrect_ |"There is an error in the email address or password" |

<br>

 - [x] **login automatically from now** on allows the system to remember the user's credentials whereas it won't do anything when it's not ticked. 

<br>


***

<a name="forgotten-passwords">

_<li>For users who have forgotten their passwords, a link is provided which will be directed in here</li>_
![forgot password](https://i.gyazo.com/24e9631f7a661c9ced59a431680bb24d.png)
> **Controller Name:** `ForgotController`

>  [Table ](https://github.com/kaira01/FORMAT/wiki/Tables#users)

<br>

| Conditions  |   Display Messages |
|---	|---	|
|_mail address format is incorrect_ | "The format of the e-mail address is incorrect or contains invalid characters." |
|_inexisting account_ |"The account was not found in the information entered. Please check again.") |

<br>

_<li>By clicking the **send** button, users will proceed to the forgot/sent page.</li>_ 
![forgot sent](https://i.gyazo.com/019d67d8430e35cf7734e5961cb2eebc.png)
> **Controller Name:** `ForgotController/sent`

<br>

_<li>The user needs to check his/her email for a message that has the activation link. Clicking the link will proceeds the user to a new page in which a new password is required.</li>_
![forgot change pass](https://i.gyazo.com/bed9da58e71bf157bf1e9c9015d74832.png)

<br>

_<li>If there are mistakes on the new password or password confirmation, the system returns this output</li>_
![forgot activate](https://i.gyazo.com/4d128619af31a6befdcaf2c850968196.png)
> **Controller Name:** `ForgotController/activated`

> **Routes:** `/forgot/activate/:code`

<br>

_<li>Else, the user completes the process of having a new password</li>_
![forgot complete](https://i.gyazo.com/675f4fdf795431674749d421a1dd6890.png)
> **Controller Name:** `ForgotController/complete`

<br>

</a>


This is the customer service/inquiry page that will help the users answer their questions. Clicking any of the links will direct the users to a new page which will prompt them to write their concerns. _(Refer to the example below)_

![member inquiry](https://i.gyazo.com/bb54cbb30785b12a99868fb12854b7d1.png)

&nbsp; &nbsp; _<sup>* This page will show up when the <u>About registration</u> link is click. *</sup>_


***
</a>

<a name="login-foreign-users">

## b. Foreign Users

In this page, enrolled users can now access the page with _/mypage_ as the default page. Since there are different types of users (for example: JPY, Korean and Thailand), the language of the pages might differ. After successful registration, these pages are the first things they'll see. 


&nbsp; &nbsp; **For Korean:**

<br>

![Korean Page](https://i.gyazo.com/9f423576d726f9baa161afa9b91cc047.png)

> **Controller Name:** `LoginController/for_foreigners`

> **Routes:** `/login`

<br>

&nbsp; &nbsp; **For Thailand:**

<br>

![Thailand Users](https://i.gyazo.com/2127ec07c4ef35f880545111ff5fdf12.png)

> **Controller Name:** `LoginController/for_foreigners`

> **Routes:** `/login`

</a>

<br>

***

<a name="login-japanese-users">

## c. Japan Users

On the other hand, there are **_six (6)_** types of Japanese Users, each lands on their respective pages: 

<br>

&nbsp; &nbsp; **`i. Premium Paid and Free Users`** goes directly to /mypage which will allow them to search for teacher. Go to [User's Homepage](https://github.com/kaira01/FORMAT/wiki/General-User's-Page-(PC)#banners) for more details. 

![Premium Paid and Free Users](https://i.gyazo.com/ba7bfed2c2e03e3d8a5b062a351f1b3f.png)

> **Controller Name:** `MyPageController`

> **Routes:** `/mypage`


***

<br>

 &nbsp; &nbsp; **`ii. Temporary Users`** go to Temporary Registration Page. By clicking the **Continue to Register** button and following the steps, users can complete the registration. 

![Temporary Users](https://i.gyazo.com/520062d9d139d1d7b4ef7177f8b015b1.png)

***

<br>

&nbsp; &nbsp; **`iii. Withdrawn Users`** won't be able to login. They've unsubscribe with the program, but they can still rejoin and continue using **NC**. Know more about account deactivation [here](https://github.com/kaira01/FORMAT/wiki/General-User's-Page-(PC)#account-deactivation). 

![Withdrawn Users](https://i.gyazo.com/fe82388fbfbc9573992aaff42f89acd9.png)

<br>

Here are some factors that users have to be mindful of: 

<li>Even if you are withdrawn once, it is possible to inherit your previous account information and rejoin. (一度退会された方でも、以前のアカウント情報を引き継いで再入会することが可能です)</li>

<li>When rejoining, data such as user information at the time of withdrawal, coins, lesson history, chat history, word book, favorites etc. will be inherited. (再入会の際は、退会時点のユーザー情報、コイン、レッスン履歴、チャット履歴、単語帳、お気に入り等のデータが引き継がれます)</li>

<li>After the re-enrollment procedure, it will be the monthly settlement date starting from the re-enrollment date. (再入会手続き以降は、再入会日を起点とした月額決済日となります)</li>

***

<br>

&nbsp; &nbsp; **`iv. Free Users`** can enjoy a free lesson, but with a limited amount of coins. 

![Free Users](https://i.gyazo.com/4fa4352a9f737ebcb3116163502bcff1.png)

> **Controller Name:** `MyPageController`

> **Routes:** `/mypage`


***

<br>

&nbsp; &nbsp; **`v. Corporate Users`** are enrolled by their company/school and can take lessons recommended to them. The representative often have the authority in most things. Additionally, he/she will pay on the user's behalf. 

![Corporate Users](https://i.gyazo.com/99026c10aa2411c6aed9bb57b30caeac.png)

> **Controller Name:** `MyPageController`

> **Routes:** `/mypage`

***

<br>

&nbsp; &nbsp; **`vi. Family Users`** are usually included on a family plan and has one representative who will pay on their behalf. 

![Family Users](https://i.gyazo.com/31c9d043ac34f54160ec33d2db1efd24.png)

> **Controller Name:** `MyPageController`

> **Routes:** `/mypage`

</a>


