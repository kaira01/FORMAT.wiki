
***
<a name="cs-top">

## LINKS

[1. Inquiries](#inquiries)

[2. Contact History](#contact-history)

</a>

***

# CS/ Inquiry

<br>


<a name="inquiries">

## Inquiries

This is the contact service/ inquiry page that allows users to raise queries regarding any troubles, concerns, issues etc.  they've encountered while using **NC** site. 

![cs](https://i.gyazo.com/550958e03296dae1b128be147f26968b.png)

> **Controller Name:** `CsController`

> **Routes:** `/cs/*`

<br>

Clicking any of the links will open a new page which will display like the one below. This page shows the type of inquiry, user's mail address and the content of inquiry as well.

![about registration](https://i.gyazo.com/257028a0b7ff48d19d546052b3232927.png)

> **Controller Name:** `CsController`

> **Routes:** `/cs/*`

_<li>If the content of inquiry's field is empty, an error message is displayed:</li>_
`"Please enter the details of your inquiry." ("お問い合わせ内容を入力して下さい。")`


***

However, the _**Inquiry Items**_ will be replace with the kind of inquiry that the user wants. As you can see, the inquiry items changed into login password as soon as the user chooses it. The same thing goes when other links are chosen. 

[![inquiry items](https://i.gyazo.com/d5d748a027ff0edb327305f30b91b679.gif)](https://gyazo.com/d5d748a027ff0edb327305f30b91b679)


***
<br>

Once the users complete their inquiry, clicking the **next** button proceeds them to the confirmation page which allows them to check whether the inputted information is correct or wrong. 

![confirm and send](https://i.gyazo.com/148d0685a6c0ba4f3060ff5c3fa504a6.png)

> **Controller Name:** `CsController/confirm_inquiry`

> **Routes:** `/cs/confirm`

<br>

Clicking the **send** button directs here while clicking the **return** button returns to the previous page. 

![complete](https://i.gyazo.com/778fd4c393feae3e00c7f7d01d38227e.png)

> **Controller Name:** `CsController/complete`

> **Routes:** `/cs/complete`


</a>


***
<a name="contact-history">

<br>

## Contact History

The contact history is a page where users can review their previous inquiries. All submitted inquiries are listed and can be viewed by users anytime. For filtered results, keywords can be entered on the search bar which will return the expected values. 

![cs history](https://i.gyazo.com/9c800355a1727d5e4b828b5297151a56.png)

> **Controller Name:** `CsController/history`

> **Routes:** `/cs/history`

> **Table Name:** [inquiries](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#inquiries)

<br>

_> Here is an example of a certain inquiry which contains a content. If users are thinking of providing replies, all they have to do is to write them down and click the **send back** button._

![no reply cs](https://i.gyazo.com/2f7f34781fe5be91baf4d406b82246f7.png)

> **Controller Name:** `CsController/history_detail`

> **Routes:** `/cs/history_detail`

> **Table Name:** [inquiries](https://github.com/kaira01/FORMAT/wiki/Database-and-Tables/#inquiries)


</a>


[Back to TOP ](#cs-top)

***

