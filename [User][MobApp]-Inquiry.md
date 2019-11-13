## Inquiry 

Allows users to contact NC management by accessing this page. Should display validation error messages if fields contain incorrect, empty and invalid entries

* If the inquiry is sent successfully, send email notification to user.  
* Show retry page if the inquiry is not sent successfully < check condition 

Controller: MobappController/cs 

[inquiry](https://gyazo.com/0a851a763010940be2d6372c19158bb1.png)

```

redirect to mobapp/retrypage if the evaluation is not saved or there are issues found ;  show communication error page (when user did not logged in to the app this will display)

screenshot >>  https://gyazo.com/182939df06c1bde27d0090b6ee073bdb 


## INQUIRY HISTORY

Displays student inquiry history. If the student is not logged, redirect to `mobapp/retrypage` and show communication error message. 

![inquiry history]() 


*** 

## FAQ 

A list of frequently asked questions are displayed which also provide answers. If language is in JPY, redirect users to `http://faq.nativecamp.net/?site_domain=ncapp`

**JPY**

* Search feature should return relevant results, else display nothing if there is no match with the search query 
* Order by | Page Limit | Sorting Order

![JPY inquiry](https://gyazo.com/f8c9ffd692848337c948dca68490121f.png)

*** 

**Other Languages**

For other languages, show a different page where a list of questions are displayed. Once clicked, should display the question and the corresponding answer. Page display limit is 10 

![other languages](https://gyazo.com/9f525c3998292b18b383f679878e1a54.png)
