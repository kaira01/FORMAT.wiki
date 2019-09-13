*** 
## LINKS 

1. [English Proficiency Tab](#english)
1. [System Check]()
1. [Learning Kit]()
1. [Demo Lesson]()
1. [Account Information]()

*** 

<a name="english">

## 1. English Proficiency Test Tab 

After applicants complete the signup process (_confirming mail and completing basic account info_), they will redirect to this tab. 

**Controller Name:** `RecruitTeacherExamController/test` &nbsp; **Routes:** `/recruit/test`

![recruit teacher exam](https://gyazo.com/335d42002f3409c3555b58999d1393f3.png)

*** 

### Recruit Test Input

For the EPT(English Proficiency Test), there will be 40 exam questions which will be answered within 20 minutes. If the exam time limit has started but no time left, test result is displayed. 

**Controller Name:** `RecruitTeacherExamController/test_input` &nbsp; **Routes:** `/recruit/test-input`

![test input](https://gyazo.com/7ab10efd6547818be24e501d4a2e848d.png)

***  

### Recruit Test Result

Displays the passing percentage of recruit. If teacher **FAILS**, (_score percentage < teacher passing rate(30%)_), teacher would not be able to login again. (see recruit login)

**Controller Name:** `RecruitTeacherExamController/test_result` &nbsp; **Routes:** `/recruit/test-result`

_Success Result:_

![recruit test result for passed teachers](https://gyazo.com/8879763fb801c904084fcac7d148c199.png)

*** 

_Fail Result:_ 

Status is set to **`0`** and teachers who failed the exam won't be able to Login. 

![fail result](https://gyazo.com/53e7f433d32a54867545fcee7043a3f0.png)

</a>
