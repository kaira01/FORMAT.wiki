

```

ON CORPORATION: 

#some pages need update especially on wording
#check this link for better presentation https://english.fdc-inc.com/school/faq . 
#arrange plus the format
#add representative account disabled > found on admin corporate registration > corporate representative can be disabled 
#contract status > as described in /school/faq

1. ADMIN CHANGES STATUS FROM ENABLED TO DISABLED WHILE CORPORATE REP IS STILL LOGIN> redirect to `/corporation/login?status=disabled_account `

2. ONCE ADMIN DISABLED THE CORPORATE REP, logging in won't be possible. Membership status for the members will be `unsubscribed or free status` 

3. ACCOUNT RESUMES BY ADMIN. settlement amount and the number of users remains the same. affected members membership status will also change

4. WHAT IS CONTRACT STATUS (normal and special)? 

*** 


 ORDER: 
2. add the school view pages 
3. counselor 
4. partner
5. admin  

*** 

/school routes: 

Router::connect('/school', array('controller' => 'corporate', 'action' => 'school'));
Router::connect('/school/reason', array('controller' => 'corporate', 'action' => 'school_reason'));
Router::connect('/school/price', array('controller' => 'corporate', 'action' => 'school_price'));
Router::connect('/school/faq', array('controller' => 'corporate', 'action' => 'school_faq'));
Router::connect('/school/cs', array('controller' => 'corporate', 'action' => 'school_cs'));
Router::connect('/school/cs/confirm', array('controller' => 'corporate', 'action' => 'school_cs_confirm'));
Router::connect('/school/cs/complete', array('controller' => 'corporate', 'action' => 'school_cs_complete'));
Router::connect('/school/project/teacher', array('controller' => 'corporate', 'action' => 'school_project_teacher'));
Router::connect('/school/testimonials', array('controller' => 'corporate', 'action' => 'school_testimonials'));
Router::connect('/school/testimonials/:id',



 ```