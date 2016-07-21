### (done)检查手机号是否能够注册 /user/mobile_check

#### 方法: POST
支持以下两种方式注册
* 注册信息以表单形式提交
* 注册信息使用json格式在POST body中提交

#### 参数: 
* 表单形式

  >(手机号)mobile: string 

#### 返回值  
* 成功  
```
  {
    "code"：0,
    "data": {}
  }
```

### (done)发送注册验证短信 /user/signup_send_sms

#### 方法: POST
支持以下两种方式注册
* 注册信息以表单形式提交
* 注册信息使用json格式在POST body中提交

#### 参数: 
* 表单形式

  >(手机号)mobile: string 

#### 返回值  
* 成功  
```
  {
    "code"：0,
    "data": {}
  }
```

### (done)注册 /user/signup

#### 方法: POST
支持以下两种方式注册
* 注册信息以表单形式提交
* 注册信息使用json格式在POST body中提交

#### 参数: 
* 表单形式

  >(手机号)mobile: string  
  >(密码)password: string  
  >(验证码)auth_code: string(4/6位)

#### 返回值  
* 成功  
```
  {
    "code"：0,
    "data": {
      "user": {
        "user_id": 123,                                         // int 用户id
        "mobile": "13344445555",                                // string 手机号码
        "nickname": "张小三",                                    // string(NULL) 昵称
        "realname": "李小四",                                    // string(NULL) 真实姓名
        "thumb": "http://static.s3.amazon.com/xxx_128x128.jpg", // string(NULL) 头像地址, 
        "rate": 48,                                             // int 用户评分 1~50
        "b_y": 2014,                                            // int(NULL) 生日-年
        "b_m": 2,                                               // int(NULL) 生日-月
        "b_d": 31,                                              // int(NULL) 生日-日
        "create_time": 13333334566,                             // int(NULL) 创建时间
        "lat": 222.3333,                                        // double(NULL) 当前纬度
        "lng": 123.1111,                                        // double(NULL) 当前经度
        "loc_report_time": 13456532132,                         // int(NULL) 位置上报时间
        "is_driver": 1,                                         // int(NULL) 是否是司机  1是  0不是
        "id_num" "230403198610222111",                          // string(NULL) 身份证号码
        "verified" : 1,                                         // int 证件是否已经认证 1是 0 否
        "company_id": 1234,                                     // int 所属公司id
        "token": "33a644c642bfae094ff44698cccadc60"             // string 登录后返回的token
      }
    }
  }
```

### (done)登录 /user/signin

#### 方法: POST
支持以下两种方式登录
* 登录信息以表单形式提交
* 登录信息使用json格式在POST body中提交

#### 参数: 
* 表单形式

  >(手机号)mobile: string  
  >(密码)password: string  

#### 返回值  
* 成功  
```
  {
    "code"：0,
    "data": {
      "user": {
        "user_id": 123,                                         // int 用户id
        "mobile": "13344445555",                                // string 手机号码
        "nickname": "张小三",                                    // string(NULL) 昵称
        "realname": "李小四",                                    // string(NULL) 真实姓名
        "thumb": "http://static.s3.amazon.com/xxx_128x128.jpg", // string(NULL) 头像地址, 
        "b_y": 2014,                                            // int(NULL) 生日-年
        "b_m": 2,                                               // int(NULL) 生日-月
        "b_d": 31,                                              // int(NULL) 生日-日
        "create_time": 13333334566,                             // int(NULL) 创建时间
        "lat": 222.3333,                                        // double(NULL) 当前纬度
        "lng": 123.1111,                                        // double(NULL) 当前经度
        "loc_report_time": 13456532132,                         // int(NULL) 位置上报时间
        "is_driver": 1,                                         // int(NULL) 是否是司机  1是  0不是
        "id_num" "230403198610222111",                          // string(NULL) 身份证号码
        "verified" : 1,                                         // int 证件是否已经认证 1是 0 否
        "company_id": 1234,                                     // int 所属公司id
        "token": "33a644c642bfae094ff44698cccadc60"             // string 登录后返回的token
      }
    }
  }
```

### (done)登出/user/signout 

#### 方法: POST
支持以下两种方式登出
* 登出信息以表单形式提交
* 登出信息使用json格式在POST body中提交

#### 参数: 
* 表单形式

  >(用户id)user_id: string  
  >(信令)token: string  


#### 返回值  
* 成功  
```
  {
    "code"：0,
    "data": {}
  }
```

## 获取评价 /user/rate [GET]

#### 请求参数
```
QueryParameter user_id[string]
QueryParameter token[string]
```

#### 返回值  
* 成功  
```
  {
    "code"：0,
    "data": {
      "star": int
    }
  }
```
