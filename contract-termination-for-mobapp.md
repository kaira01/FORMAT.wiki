```
#working

```

## Contract Termination 

User deactivates his/ her account. For members under a family plan, they are not allowed to terminate their contract. Should display this [page](https://gyazo.com/b2150c423749aa99bfad8448fd1256e8.png) if they try to terminate their contract 

```
> if user is already withdrawn, redirect to mobapp deactivation done page
> redirect if settlement is processing, /mobapp/deactivation/error
> redirect to deactivation page for application if user is registered using Apple or Google,  show trial campaign for users whose currency is in JPY 
> redirect to retry page [static page] if there are errors in the token 
> family members are not allowed to terminate their contract, but family representative can and will terminate all other contracts if done successfully. //screenshot >> https://gyazo.com/b2150c423749aa99bfad8448fd1256e8.png




what membership types are allowed to terminate contract ? 
1. Premium Plan(Paid)	
2. Free	
3. Paid (Failed Settlement)	
4. Free (Trial Again)	

```

### Notice Before Withdrawal 

Trial Campaign notice is displayed for users whose currency is in JPY. 


user deactivation confirm - set memo on admin 

### UNSUBSCRIBE QUESTIONNAIRE 

User answers the questionnaire. Store and save answers to admin unsubscribe questionnaire. closing the page refreshes the app and redirects the user to the re-registration  




