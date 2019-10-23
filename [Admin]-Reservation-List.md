## Reservation List

Displays appointment information of students based on the search conditions:  

* Page display limit is 20 
* Default reservation time is today
* Maximum limit for the csv downloads would be 31 days 

*** 

**Controller Name:** `AppointmentInformationController` &nbsp; **Routes:**  `/admin/appointment-information` 

![reservation list](https://gyazo.com/6962966dc184c502ada0cc982c4bde6f.png)
![reservation list](https://gyazo.com/9d378447fbaf090bec1c72759f5d1853.png)

<br />

### Download as CSV


*** 

admin can cancel reservations that are on reservation only. status would be admin cancellation + the hours the lesson was cancelled 

once admin / student cancels the reservation, status modification would be disabled. 
