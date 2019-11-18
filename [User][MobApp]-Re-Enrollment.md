## Re-Enrollment/ Re-Subscribe

1. [Re-registration (Registered Credit Card)](#registered)
1. [Re-registration (New Credit Card)](#new)

*** 

Withdrawn users will have to re-enroll/ re-subscribe in order to use the features again. Clicking the re-subscribe link redirects the user to this page. 

![reregister](https://gyazo.com/e007da738c89268195877b307b030843.png)

*** 

For users who are also a representative of a family account, display this modal. Clicking the how to resume with a family plan link redirects to the faq page. 

* For registered credit card, redirect to confirmation page. 
* If user uses the new credit card, show credit card change page 

*** 

![re-register credit card](https://gyazo.com/07275907fa9f9c75082a6127f3569d38.png)
![re-register credit card](https://gyazo.com/3af15d7121ed64fe89d3837606e08966.png)

*** 

<a name="registered">

### 1. Re-registration (Registered Credit Card)

User re-registers account using the registered credit card. Display **"Registration with the entered email address could not be confirmed"** message if the email and status of user does not exist. 

![reregistration registered cc](https://gyazo.com/62fac25ff1315cbc2a663ad8a4b82912.png)

*** 

**[STEP 1:] CONFIRM CREDIT CARD APPLICATION** 

Redirect to this page if user uses the registered credit card for the re-enrollment process. 

![confirm cc application](https://gyazo.com/62fac25ff1315cbc2a663ad8a4b82912.png)

*** 

**[STEP 2:] WELCOME BACK** 

If the registered credit card is a success card, returns a welcome back message to the user.  

![welcome back](https://gyazo.com/a1a7bddea31d01b6cdbe78e45333749b.png)

</a>

*** 
<a name="new">

### 2. Re-registration (New Credit Card)

User re-enrolls his/her account using a new credit card. Should redirect to credit card change page for new credit card. 

* If the credit card is a failed card, return error message: **"Error: Payment Failure"**
* Redirects to confirm page if the card is successful 

*** 

![re-registration new credit card](https://gyazo.com/c9f590523076d6088c61b6d49d0e6788.png)

</a>

```

if failed >> display error:payment failure 
if success >> confirmation page 


step 3: user can immediately proceed with the re-registration 

step 4 : user receives a welcome back modal >> https://gyazo.com/a1a7bddea31d01b6cdbe78e45333749b . family plan is not resumed unless the user decides on it 

*** 


``` 

*credit card re-application (new - failed)
user re-registers a new failed credit card - what will happen next? display the credit card change page and proceed to step 3 if the process is ok 
>> should not proceed to step 4 since there is an error: payment failure 



