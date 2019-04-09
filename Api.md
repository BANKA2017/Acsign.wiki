## 登录相关
登录相关的接口就两个，移动端和网页端

### 网页登录
#### Reuqest

- Method: **POST**
- URL: ```https://id.app.acfun.cn/rest/web/login/signin```
- Headers：
  - Content-Type:application/x-www-form-urlencoded
- Body:
```
    "username" : "YOUR_USERNAME",
    "password" : "YOUR_PASSWORD",
    "key" : null,
    "captcha" : null
```

#### Response
- Body
```
{
  "result" : 0,
  "img" : "YOUR_AVATAR",
  "userId" : 1,
  "username" : "YOUR_USERNAME"
}
```

注：只有短期内多次登录才需要输入验证码，所以`key`及`captcha`只需留空；`userid`为用户uid，此处`1`只为表明其类型为整型
### 客户端登录
#### Reuqest

- Method: **POST**
- URL: ```http://account.app.acfun.cn/api/account/signin/normal```
- Headers：  
  - Content-Type:application/x-www-form-urlencoded
- Body:
```
    "username" : "YOUR_USERNAME",
    "password" : "YOUR_PASSWORD",
    "cid" : "ELSH6ruK0qva88DD"
```

#### Response
- Body
```
{
  "name":"VDATA",
  "url":"",
  "errorid":0,
  "errordesc":"",
  "vdata":
    {
      "token":"[ACCESS_TOKEN]",
      "expiration":1556779288,
      "check_password":0,
      "check_real":0,
      "oauth":0,
      "acPasstoken":"[ACPASSTOKEN]",
      "acSecurity":"[ACSECURITY]",
      "acPostHint":"[ACPOSTHINT]",
      "passCheck":true,
      "s2s-code":"[S2S-CODE]",
      "info":
        {
          "avatar":"http:\/\/cdn.aixifan.com\/dotnet\/artemis\/u\/cms\/www\/201806\/XXXX.jpg",
          "username":"[YOUR_USERNAME]",
          "userid":1,
          "mobile":"",
          "group-level":1,
          "mobile-check":0
        }
    },
  "version":"1.0"
}
```

注：`cid`的值固定不变，`userid`处`1`只为表明其类型为整型
## 检查签到
### 网页端检查签到
#### Reuqest

- Method: **GET**
- URL: ```http://www.acfun.cn/webapi/record/actions/signin?channel=0```
- Headers：
  - Cookie: [YOUR_COOKIE]

#### Response
- Body
```
{
  "code":200,
  "data":true,
  "message":"OK"
}
```

### 客户端检查签到
#### Reuqest

- Method: **POST**
- URL: ```http://api.new-app.acfun.cn/rest/app/user/hasSignedIn```
- Headers： 
  - Content-Type:application/x-www-form-urlencoded
  - acPlatform: ANDROID_PHONE
  - Cookie: acPasstoken=[YOUR_ACPASSTOKEN]
- Body:
```
    "access_token" : "YOUR_ACCESS_TOKEN"
```

#### Response

- Body

```
{
  "result":0,
  "hasSignedIn":true,
  "host-name":"hb2-acfun-kcs075.aliyun",
  "continuousDays":0
}
```

## 签到
### 网页端(旧)
#### Reuqest

- Method: **POST**
- URL: ```http://www.acfun.cn/webapi/record/actions/signin?channel=0```
- Headers：
  - Cookie: [YOUR_COOKIE]

#### Response

- Body

```
有待补全
```

### 网页端(新)

```
有待补全
```

### 客户端

#### Reuqest

- Method: **POST**
- URL: ```http://api.new-app.acfun.cn/rest/app/user/signIn```
- Headers： 
  - Content-Type:application/x-www-form-urlencoded
  - acPlatform: ANDROID_PHONE
  - appVersion: 5.14.0.655
  - Cookie: acPasstoken=[YOUR_ACPASSTOKEN]
- Body:
```
    "access_token" : "YOUR_ACCESS_TOKEN"
```

#### Response

- Body

```
有待补全
```

## 投蕉

```
有待补全
```
