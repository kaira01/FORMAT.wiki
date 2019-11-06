```
##working
```

## Receivable Payments 

Displays payment receivables of the users based on Reservation ID.  Status and Event ID should reflect and link should redirect admin to reservation list. 

Receivables allow users to make a reservation without 


* Page display limit is 20 
* Data are arranged in descending order based on ID 

**Controller Name:** `PaymentReceivableReservationController` 


![receivable payments](https://gyazo.com/9624459837e0437bc490366972e57c4c.png)
![receivable payments](https://gyazo.com/4d547e21ea974769d1bf949702dfc448.png)


```

//index 

page display limit is 20 
data are arranged in descending order based on ID 

default date is specify by yourself - a month ago 

salesCondition()

!valid start date - Specify the date (start date) format in [YYYY-MM-DD].
!valid end time - Start time that must be less than the end time.
start time is greater than end time - Start time that must be less than the end time.


downloadCSV()

updatePaymentReceivableStatus()


NotFoundException message: "missing post parameters" is used to check if not empty 
no data : "missing post parameters"
success: Receivable payment has been updated! 
fail : unable to save payment receivable 


