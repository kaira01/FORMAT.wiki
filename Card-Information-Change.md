***
## LINKS 

***

## 1. Card Information Change 

Users can change/ update the information of their credit card. 

![credit card info change](https://gyazo.com/064029ee59ec80c997286c39a6b818e7.png) 


***
* fail and success cards follow the same conditions 

* 

* even if the cards were successfully registered, users won't still be able to have the privileges that success cards have. users will redirect to the settings page afterward. 

![fail card complete]https://gyazo.com/4988c88fd1445f9f7b066979ec19711b


For fail cards, 


```
redirect error for corporate user > https://gyazo.com/d1786ea452050b85248756c077b26a21.png 
free user > towards the free membership can not be card change ("無料会員の方はカード変更ができません。") 

```
```
|  Conditions|  Error Messages |
|:---:	|:---:  |
|_empty credit card number_ | "Please enter "card number." ("「カード番号」を入力してください。") |
|_invalid credit card number_ |" Please input "Card number" correctly." ("「カード番号」を正しく入力してください。") |
|_no selected EXPIRATION date MONTH_ | "Please enter "expiration date (month)." ("「有効期限(月)」を入力してください。")|
|_no selected YEAR for expiration date_ | "Please enter "expiration date (year)." ("「有効期限(年)」を入力してください。")|
|_no selected EXPIRATION date MONTH and YEAR_ | "Please enter "expiration date (year)." ("「有効期限(年)」を入力してください。")|
|_credit card name is incorrect / empty/ has special chars_ | "Card name incorrect Please enter the name written on the credit card in single-byte alphabets."("カード名義が正しくありません　クレジットカードに記載されている名前を半角英字で入力してください。") |
|Failure Order| "Error:Payment Failure" ("Error:決済失敗")|
|Under Maintenance|"Error:Under Maintenance" ("Error:メンテナンス中")|
|Connection Error |"Error : Connect Error"|
|TelNo Error|"Error:The phone number is incorrect Please enter in single-byte numbers. The hyphen (-) is not necessary." ("Error : 電話番号が正しくありません　半角数字で入力してください。ハイフン(-)は必要ありません。")|
|Invalid IP client| "Error:Payment failure" ("Error : 決済失敗")|
```