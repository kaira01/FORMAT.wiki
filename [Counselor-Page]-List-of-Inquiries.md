<a name="top">

## List of Inquiries 

1. [Inquiry Detail](#detail)
1. [Add/ Create New Inquiry](#add)
1. [Edit/ Update Inquiry Detail](#edit)

</a>

***

Displays a list of inquiries from the users side. Filtered results would display based on inputted values and form validation errors will show for any errors on the fields. 

* Page Limit is 20 
* Rows are arranged in Descending Order based on Date and Time  

<br />

**Controller Name:** `CounselorInquiryController` &nbsp; **Routes:** `user/counselor/inquiry`

![list of inquiry](https://gyazo.com/ccd45d8ef921512fbeb45c54d2dbbddd.png)
![list of inquiry](https://gyazo.com/40acdba53423167861056159ac691161.png)

***

<a name="detail">

### Inquiry Detail

Counselor admin can choose a specific inquiry by clicking the Inquiry Number Choosing one opens a detailed Any modifications performed will reflect on the Admin side. 

***

**Controller Name:** `CounselorInquiryController/detail` &nbsp; **Routes:** `user/counselor/inquiry/detail/*`

![counselor inquiry detail](https://gyazo.com/d877dc697aa8000062263f0ab41009b0.png)
![counselor inquiry detail](https://gyazo.com/8bf83517bd0d6f31a7371fc89284c944.png)
![counselor inquiry detail](https://gyazo.com/a137ac630ed8478e53d3365dbe310166.png)

</a>

*** 

<a name="add">

### Add/ Create New Inquiry

Counselor admin can add an inquiry on student's behalf and the new inquiry details would be save on the Admin with the updated status. Last responder would be the counselor admin 

|Possible Scenarios|Expected Output|
|:---:|:---:|
|_existing member's ID_|auto-fill the member name and mail address fields once the search button is clicked |
|_member ID textbox is empty_|returns flash message "Member doesn't exist"|
|_inquiry is ok_|redirect to `/user/counselor/inquiry` and flash "Inquiry saved and sent" message|
|_errors in inquiry_|returns "Failed to save inquiry" message |

*** 
**Controller Name:** `CounselorInquiryController/add` &nbsp; **Routes:** `/user/counselor/inquiry/add/*` 

![add inquiry screenshot](https://gyazo.com/0facd91266111b27b506f6d4b0afe807.png)

</a>

***

<a name="edit"> 

### Edit/ Update Inquiry Detail 

Editing/ updating the inquiry can also be done in counselor inquiry detail. Status can be updated  & counselor admin can also provide a reply to the user. 

![update status](https://gyazo.com/dd645c136c30c11699add67de32fe48d.png)
![update status](https://gyazo.com/48ea15536afeb6aef59bcc88a7f66a58.png)


</a>

<br />