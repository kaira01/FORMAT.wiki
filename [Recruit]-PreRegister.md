
## Recruit Preregister 

**Controller Name:** `RecruitController/preregister` &nbsp; **Routes:** `/recruit/preregister`

*** 

* Router::connect('/recruit/preregister', array('controller' => 'Recruit', 'action' => 'preregister'));
* Router::connect('/recruit/complete', array('controller' => 'Recruit', 'action' => 'preregister_complete'));

```

preregister()

. check submitted email > errormsg ("The email address you have entered is invalid"). if this is ok, user proceeds to /recruit/complete 

. if the teacher registration is complete, redirect recruit to the homebased site, else send mail to teacher 

render view /recruit/complete 