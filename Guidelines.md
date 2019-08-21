//resume in creating links and acquiring screenshots 

*** 
<a name="top">

## LINKS 

GUIDELINES 
<details><summary>ORIENTATION</summary><p>

* [Orientation]()
* [Tools and Applications]() 
* [Teacher's Website]()
* [Teacher's Profile]()
* [Procedures, Policies and Admin Support Team]()
* [Learning Kit]()

</p></details>

***

<details><summary>TUTOR'S HOMEPAGE</summary><p>



* [Tutor's Homepage]()
* [Tools and Functions]()

</p></details>

*** 
<details><summary>PROHIBITED LIST AND DISMISSAL PROCEDURES</summary><p>

* [Prohibitions]()

</p></details>

*** 


</a>

*** 

## 1. Guidelines

**Login Attempts When Accessing Guidelines**

Description: Logged out teachers try to access the guide page. System returns an error page. Teachers will redirect to Login Page. 

|Scenarios|Possible Outputs|
|:---:|:---:|
|_error in email address_|"Please enter your email address."|
|_error in password_|"Please enter your password."|
|_error in teacher data (either in email, password or both)_|"The email address or password you entered is not valid."|
|_error in teacher data and home flag=0 (check if office teacher)_|"This guide page is for home base teacher only."|

*** 

Depending on the Tutor Category, Guidelines might be **`DISABLED`** and won't be access by teachers. 

**Controller Name:** `GuideController/home` &nbsp; **Routes:** `/guide`

![guidelines](https://gyazo.com/ebfa4ef5b974769ff6414eb893ed2234.png) 

*** 

## Orientation 

### Orientation 

**About Our Companies** 

**Controller Name:** `GuideController/page` &nbsp; Routes: `/guide/orientation/companies`

![orientation main page](https://gyazo.com/e42cb0b47c9e1ef5b115d43af777f1d9.png)

*** 

### Tools and Application 

**Speedtest** 

**Controller Name:** `GuideController/page` &nbsp; **Route:** `/teacher/guide/orientation/speedtest`

![speedtest](https://gyazo.com/6bf6bd3aecaf63b67b5946e3a2a4215e.png)

*** 

**Taboos** 

**Controller Name:** `GuideController/page` &nbsp; **Route:** `/teacher/guide/orientation/taboos`

![speedtest1](https://gyazo.com/b3d7fced7684e1499a1330e6b18499c0.png)  
![speedtest2](https://gyazo.com/b284e2d1a9d1c77009d2a432d9644252.png)
                 
*** 

### Teacher's Website

**Management Schedule**

**Controller Name:** `GuideController/page` &nbsp; **Route:** `/teacher/guide/orientation/schedule`

![management schedule](https://gyazo.com/e6fe1d9753d7867b4b0aa2f7c95f70ab.png)

***

**Lesson Slot Status**

**Controller Name:** `GuideController/page` &nbsp; **Route:** `/teacher/guide/orientation/slots`

![lesson slot status](https://gyazo.com/17e168cb8d678e70c8d3af871904f3fa.png)

*** 

### Teacher's Profile

**Profile Photo**

**Controller Name:** `GuideController/page` &nbsp; **Route:** `/teacher/guide/orientation/photo`

![profile photo](https://gyazo.com/21e8b4c87613585b59a6c2ddd3f452be.png)

*** 

**Student's Rating** 

**Controller Name:** `GuideController/page` &nbsp; **Route:** `/teacher/guide/orientation/rating`

![students rating](https://gyazo.com/abca161bff8517140b998a09941d62d5.png)

*** 

**Student's Review**

**Controller Name:** `GuideController/page` &nbsp; **Route:** `/teacher/guide/orientation/review`

![student's review](https://gyazo.com/80c8b5dc4dff0cde39b031fce06e47bc.png)

*** 

**Steps to view your profile** 

**Controller Name:** `GuideController/page` &nbsp; **Route:** `/teacher/guide/orientation/profile`
 
![step1](https://gyazo.com/e600e03944efce2f9b03e76a4f37e2d7.png)
![step2](https://gyazo.com/2019fd05022728ed11c61f0e259c2fae.png)

*** 

### Procedures, Policies and Admin Support Team 

**SOP for Sudden Class** 

**Controller Name:** `GuideController/page` &nbsp; **Route:** `/teacher/guide/orientation/sudden_slot`

![sop1](https://gyazo.com/c112ee16557dc8990c977175785ad3b7.png)
![sop2](https://gyazo.com/2dd95adde4fec1a48bb3181381eda1da.png)
![sop3](https://gyazo.com/7da5fb9b5eb79074ab10631be7906a34.png)
![sop4](https://gyazo.com/0e1a5de95017222281d75def56a07b7e.png)
![sop5](https://gyazo.com/19ece6dca3877684e534cc53c5551b51.png)
![sop6](https://gyazo.com/1a3c2ebb5232f255c5a7c4c2b8c85cc9.png)

*** 

**SOP for Booked Class**  

**Controller Name:** `GuideController/page` &nbsp; **Route:** `/teacher/guide/orientation/booked_slot`

![sop1](https://gyazo.com/d9f5f63c4d881ce697e871b89da5645d.png)
![sop2](https://gyazo.com/a233bc19e458135da413c13ba6be0330.png)
![sop3](https://gyazo.com/a6e9ffc1d67bae1508ebd22e5ff22f69.png)
![sop4](https://gyazo.com/1e2fcf1e2ff5e6a3faa3ceee85b4a0e8.png)
![sop5](https://gyazo.com/7173f2a6250852ef7502e93511ca2546.png)
![sop6](https://gyazo.com/ad955c7112678e1dc9692989709b1018.png)
![sop7](https://gyazo.com/759a55af4e294b5970dcb7cd0a2dcd26.png)

*** 

**Reminders for the Sudden Slot Classes while on Standby** 

**Controller Name:** `GuideController/page` &nbsp; **Route:** `/teacher/guide/orientation/sudden_slot_reminder`

![reminders for class while on standby](https://gyazo.com/52f371a8b7ec543b10810d9ff748b142.png)

*** 

**In the case of an unexpected lesson** 

**Controller Name:** `GuideController/page` &nbsp; **Route:** `/teacher/guide/orientation/unexpected_lesson`

![case1](https://gyazo.com/6d21dae39400c096821af6849198f371.png)
![case2](https://gyazo.com/2dcc32b458ef10b77340b7713d4f7e8a.png)
![case3](https://gyazo.com/67fd43bdf76310da29df9b65960ae97b.png)
![case4](https://gyazo.com/feda393aa087fffb61f63d654fe8c43d.png)
![case5](https://gyazo.com/93d53bb78fe93722fe17cb611abbb0c1.png)

*** 

**Account deactivation** 

**Controller Name:** `GuideController/page` &nbsp; **Route:** `/teacher/guide/orientation/deactivation`

![acct deactivation](https://gyazo.com/632feec3cd9e1704a3f3f78e6598e0ba.png)

*** 

**Support Groups** 

**Controller Name:** `GuideController/page` &nbsp; **Route:** `/teacher/guide/orientation/support`
 
![support groups](https://gyazo.com/9ecded329d16f47031d591249f76a6d6.png)

*** 

### Learning Kit 

**Learning Kit*

**Controller Name:** `GuideController/page` &nbsp; **Route:** `/teacher/guide/orientation/learning_kit`

![learning kit1](https://gyazo.com/8f2a0f08c8c08c107acf26d2a0afb5f6.png)
![learning kit2](https://gyazo.com/46f1a76bc25d7222a40e4204a0e87f70.png)
![learning kit3](https://gyazo.com/40c41084a6c289a6b65214a187553bbf.png)
![learning kit4](https://gyazo.com/44314f74b84d894651f5aeafad9f2a97.png)
![5](https://gyazo.com/66dde073f0e26245d0c97f7618ab0f09.png)
![6](https://gyazo.com/ecb9dad9685d1ac58f0ceb35bb44dea5.png)
![7](https://gyazo.com/21d2eeceab1c7f89964e15262bd40008.png)
![8](https://gyazo.com/679403783c6894fd0c0a11876ac9e680.png)
![9](https://gyazo.com/9a381083cc5e46c5f76a69b4c5aa1d75.png)

<br />

[Back to TOP](#top)
 

