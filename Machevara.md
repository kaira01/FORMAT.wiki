## Homepage API

- This must be called every time home page needs to show

- local, staging and live url: `/ios/get_home_page/`

- Method: GET 


### Parameters 

> version 

- required 

> male_member_id

- required only if logged in 

> is_mens

- required only if need to switch to men's feature

### Sample Call 

```
{"events":
[{"code":"default_event_image","name":"\u73fe\u5728\u653e\u9001\u4e2d\u306e\u756a\u7d44\u306f\u3042\u308a\u307e\u305b\u309
3\u3002","description":"","img_url":"https:\/\/stginn.blob.core.windows.net\/inn\/variety_event\/event_top_image_1_id\/5cf
f3cfe-0acc-4a8f-9afa-481e0a000005.png","is_today":false,"is_ongoing":false,"date":"","day":"","time":""}],"talents":
[],"alert":["mailbox","force_update"]}
```

### Sample Response 

https://www.writeurl.com/text/vvcwcpnowbr1sfsc4unm/vxpq9k3zikkkp6m5lgve/88urjd9jhmcxsxjvoh6h

- **`events array`** = this is use in carousel part, "code" value to use in showing event details page

- **`talents array`** = this is use in home page body, "talent_id" value to use in entering the room

- **`alert array`** = this contains strings used as flags for logged in users only, below are values and corresponding events triggered


1. "information": this means there is new information in information page, need to show red circle beside "インフォメーション" menu [admin link: http://admin.stg.inn.inmgt.com/Variety/variety_info/information_index?mode=member]

2. "mailbox": this means there is new item in mailbox, need to show red circle beside "メールボックス" menu [admin link: http://admin.stg.inn.inmgt.com/information/member_mail_index?service_type=variety]

3. "mailbox_talent": for talent only, this means there is new item in talent mailbox, need to show red circle beside "お知らせ" menu

4. "bonus_smiles": this means user just given 500 bonus smiles for the day, need to add 500 or [10000-(10000-current smiles) if will exceed to max] smiles in user smiles in side menu and show pop up with this japanese texts "ログインボーナス！スマイル500個ゲット！"

5. "curfew": for talent only, this means talent is not allowed to broadcast, need to disable broadcast start button and display this japanese texts "中学生は20時以降、\n満18歳未満は22時以降の配信は出来ません。" in side menu above broadcast start button [talent to use is user:talent53 pass:talent53, curfew will only be true after 8pm test this during OT]

6. "force_update": this means app need to force update, need to show pop up with this japanese texts "新しいバージョンがあります。引き続きご利用になるには、新しいバージョンをインストールして下さい。OKをタップするとストアへ移動します。" and once OK button inside the pop up is clicked need to open app store and redirect to https://itunes.apple.com/us/app/mashebara-yun-neng-renniyorunetto/id878554907?l=ja&ls=1&mt=8


***

## Machevara Login API 

After successful login,  need to show the page on where the login modal was shown. 

- if native page, need to pass the returned ""male_member_id"" value as parameter 

- if webview page, need to pass the returned ""token"" value as parameter

- local, staging and live url: `/ios/login/`

- Method: POST 


### Parameters 

> version 

- required 

> login_id (this can be user_id or email)

- required 

> password 

- required 

### Sample Call 

```
curl --data "version=3.0.9&login_id=user32&password=user32a" 
```

```
{"is_success":false,"error_1a":"\u30e1\u30fc\u30eb\u30a2\u30c9\u30ec\u30b9 \/ 
ID\u3092\u5165\u529b\u3057\u3066\u304f\u3060\u3055\u3044","error_1b":"\u534a\u89d24\uff5e16\u6587\u5b57\u4ee5\u5185\u3067\
u30d1\u30b9\u30ef\u30fc\u30c9\u3092\u5165\u529b\u3057\u3066\u304f\u3060\u3055\u3044"}
```

### Sample Response 

- **`is_success`** = true if login successful, otherwise false

- **`login_info array`** = all the values need to save in session

- **`male_member_id`** = need to pass as parameter in native page api

- **`token`** = need to pass as parameter in webview page api

- **`is_max_smiles`** = if true, need to show the max sign above user smiles in side menu

```
"{
    ""is_success"": true,
    ""login_info"": {
        ""male_member_id"": ""3"",
        ""is_talent"": false,
        ""code"": ""user1"",
        ""name"": ""user1"",
        ""img_url"": https://stginn.blob.core.windows.net/inn/male_profile/profile_image_id/561caf68-62d0-450f-88fc-a2fc0a000004.png,
        ""points"": 999000,
        ""smiles"": 4000,
        ""is_max_smiles"": false,
        ""token"": ""5792cd95-661f-4756-a1f1-5dceeff2c519"",
        ""login_key"": ""7f6ffaa6bb0b408017b62254211691b5""
    }
}

// if fail
{
    ""is_success"": false,
    ""error_1a"": ""if 1st error message is true"",
    ""error_1b"": ""if 2nd error message is true"",
    ""error_2"": ""if 3rd error message is true""
}"

```




***

## Machevara Register API 

After successful registration, need to call the login api and pass the email and password as parameters and show the page on where the registration modal was shown

- if native page, need to pass the returned ""male_member_id"" value of the login api call as parameter

- if webview page, need to pass the returned ""token"" value of the login api call as parameter"

- local, staging and live url: `/ios/register/`

- Method: POST 


### Parameters 

> version

- required 

> email 

- required 

> password

- required 

> nick_name

- required 

 
### Sample Call

```
curl --data "version=3.0.9&email=user50@gmail.com&password=user50&nick_name=user50" 
```
http://variety.stg.inn.inmgt.com/ios/register/

### Sample Response

```
"{
    ""is_success"": true,
}

// if fail
{
    ""is_success"": false,
    ""error_1a"": ""if 1st error message is true"",
    ""error_1b"": ""if 2nd error message is true"",
    ""error_1c"": ""if 3rd error message is true"",
    ""error_2"": ""if 4th error message is true""
}"

```
**`is_success`** = true if registration successful, otherwise false


***

## Get Viewer Count API 

- This is used in home page 'update viewer count every 10 seconds' spec

- local, staging and live url: `/ios/get_viewer_count/`

- Method: GET 

### Parameters 

> version 

- required 

> male_member_id

- required only if logged in 

> chat_room_ids[]

- required


### Sample Call

```
{"23124":0,"24242":0,"alert":["mailbox","force_update"]}
```

### Sample Response

- **`numbered index`** = this is the chat_room_id passed and the value is the number of viewers in that room

- **`alert array`** = this contains strings used as flags for logged in users only (same explanation in home page api) 

```
"{
    ""23124"": 0,
    ""24242"": 0,
    ""alert"": [""information"", ""mailbox"", ""bonus_smiles""]
}"
```


***

## Get Random Nickname API 

- Method: GET 

- local, staging and live url: `/ios/get_random_nick_name/`

### Sample Call

http://variety.stg.inn.inmgt.com/ios/get_random_nick_name/

### Sample Response

```
"Mr.K"
```

***

## Get Free Page API 

- This must be called every time free page needs to show

- local, staging and live url: `/ios/get_free_page/`

- Method: GET 

### Parameters

> version

- required 

> male_member_id

- required only if logged in

> is_mens

- required only if need to switch to men's feature

> is_in_follow_live_page

- optional 

- need to add this if this api called from follow live page

- value equal to 1


### Sample Call

http://variety.stg.inn.inmgt.com/ios/get_free_page/?version=3.0.9&male_member_id=3&is_mens=1

### Sample Response

https://www.writeurl.com/text/d4y38mhvg78nl553bhdb/38vys5cdxsai65upx7eg/zp1x0m4xcsesiaj4e80a

- **`talents array`** = this is use in free page body, ""talent_id"" value to use in entering the room

- **`alert array`** = this contains strings used as flags for logged in users only (same explanation in home page api)


***

## Get Live Page API

- This must be called every time live page needs to show

- local, staging and live url: `/ios/get_live_page/`

- Method: GET 

### Parameters 

> version 

- required

> male_member_id

- required only if logged in

> is_mens

- required only if need to switch to men's feature

> is_live_talents_only

- used in search talent page

- value must be equal to 1

> is_live_events_only

- used in search event page

- value must be equal to 1


### Sample Call

http://variety.stg.inn.inmgt.com/ios/get_live_page/?version=3.0.9&male_member_id=3&is_mens=1

**For Search Talent:** 
```
{"talents":
[{"talent_id":"768","code":"lj234","name":"Liyah","name_furigana":"\u53e4\u91ce\u611b\u5948","img_url":"https:\/\/stginn.b
lob.core.windows.net\/inn\/talent\/icon_image\/5cbea9a6-b668-498b-bebd-
45310a000005.png","event_code":"JULY2","event_name":"JULY2","event_description":null,"is_radio":false,"is_followed":false}
,
{"talent_id":"610","code":"fdcitalent2","name":"fdcitalent2","name_furigana":"","img_url":"https:\/\/stginn.blob.core.wind
ows.net\/inn\/talent\/icon_image\/59659939-e474-4280-aefd-
22b50a000005.png","event_code":"JULY2","event_name":"JULY2","event_description":null,"is_radio":false,"is_followed":false}
,
{"talent_id":"611","code":"fdcitalent3","name":"fdcitalent3","name_furigana":"","img_url":"https:\/\/stginn.blob.core.wind
ows.net\/inn\/talent\/icon_image\/59433f52-3c58-44c2-8b91-
a8e60a000005.jpg","event_code":"JULY2","event_name":"JULY2","event_description":null,"is_radio":false,"is_followed":false},
{"talent_id":"684","code":"sharontest","name":"sharontest","name_furigana":"test","img_url":"https:\/\/stginn.blob.core.wi
ndows.net\/inn\/talent\/icon_image\/5b6bb53a-0cc8-4c03-90db-
496a0a000005.jpg","event_code":"JULY2","event_name":"JULY2","event_description":null,"is_radio":false,"is_followed":false}
,
{"talent_id":"668","code":"J1","name":"\u5317\u6751\u62d3\u6d77","name_furigana":"","img_url":"https:\/\/stginn.blob.core.
windows.net\/inn\/talent\/icon_image\/5b063456-6680-4f1c-97c8-
655e0a000005.jpg","event_code":"lemtestbarrage","event_name":"testlem","event_description":null,"is_radio":false,"is_follo
wed":false}],"alert":["force_update"]}
```
**For Search Event:**
```
{"events":[{"code":"JULY2","name":"JULY2","description":null,"img_url":null,"from":"2019\/07\/02","to":"2019\/07\/03"},
{"code":"lemtestbarrage","name":"testlem","description":null,"img_url":null,"from":"2019\/07\/02","to":"2019\/07\/05"}],"a
lert":["force_update"]}
```
### Sample Response

https://www.writeurl.com/text/t6jk3vc7cr9vuzmmzfex/v3amm86u0fir80hm00q2/nwerona03lslzm8mbosg


**`talents array`** = this is use in live page body, ""talent_id"" value to use in entering the room

**`events array`** = this is use in todays scheduled events part, ""code"" value to use in showing event details

**`alert array`** = this contains strings used as flags for logged in users only (same explanation in home page api)


***

## Get Follow Page API 

- This must be called every time follow page needs to show

- local, staging and live url: `/ios/get_follow_page/`

- Method: GET  

### Parameters 

> version 

- required 

> male_member_id

- required

> is_mens

- required only if need to switch to mens feature


### Sample Call

http://variety.stg.inn.inmgt.com/ios/get_follow_page/?version=3.0.9&male_member_id=3&is_mens=1


### Sample Response

https://www.writeurl.com/text/ejdqxttqrjr088f8tcu7/qdl6dj3o89uuz7ea7smc/r5evph66jgquyv5bn6pw

**`talents array`** = this is use in follow page body, ""talent_id"" value to use in entering the room

**`alert array`** = this contains strings used as flags for logged in users only (same explanation in home page api)

