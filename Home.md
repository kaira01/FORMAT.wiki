

```

ON CORPORATION: 

#some pages need update especially on wording
#check this link for better presentation https://english.fdc-inc.com/school/faq . 
#arrange plus the format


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