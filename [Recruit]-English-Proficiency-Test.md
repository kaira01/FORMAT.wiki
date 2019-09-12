```
AGENDA: 



```

## 1. English Proficiency Test Tab 

After applicants complete the signup process (_confirming mail and completing basic account info_), they will redirect to this tab. 

**Controller Name:** `RecruitTeacherExamController/test` &nbsp; **Routes:** `/recruit/test`

![recruit teacher exam](https://gyazo.com/335d42002f3409c3555b58999d1393f3.png)

*** 

### Recruit Test Input

For the EPT(English Proficiency Test), there will be 40 exam questions which will be answered within 20 minutes. Teacher exam passing rate is **30%**. 

**Controller Name:** `RecruitTeacherExamController/test_input` &nbsp; **Routes:** `/recruit/test-input`

![test input](https://gyazo.com/7ab10efd6547818be24e501d4a2e848d.png)

```
lack some conditions here

```

***  

### Recruit Test Result

Displays the passing percentage of teacher. If teacher **FAILS**, (_score percentage < teacher passing rate(30%)_), teacher would not be able to login. 

**Controller Name:** `RecruitTeacherExamController/test_result` &nbsp; **Routes:** `/recruit/test-result`

![recruit test result for passed teachers](https://gyazo.com/8879763fb801c904084fcac7d148c199.png)

```
lack some conditions here. might have to redo the process to see the result 

***

