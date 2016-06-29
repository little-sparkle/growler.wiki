### 注册 /user/signup

#### 方法: POST
支持以下两种方式注册
* 注册信息以表单形式提交
* 注册信息使用json格式在POST body中提交

#### 参数: 
* 表单形式

  >(手机号)mobile: string  
  >(密码)password: string  
  >(验证码)auth_code: string(4/6位)

* json格式  
  ```
  {
    "mobile": "string",
    "password": "string",
    "auth_code": "string"
  }
  ```

#### 返回值  
* 成功  
```
  {
    "code"：0,
    "message": "success",
    "data": {
      "token": "33a644c642bfae094ff44698cccadc60"
    }
  }
```
* 失败  
```
  {
    "code"：-1,
    "message": "something is wrong",
    "data": {} // optional
  }
```

### 登录 /user/signin

#### 方法: POST
支持以下两种方式登录
* 登录信息以表单形式提交
* 登录信息使用json格式在POST body中提交

#### 参数: 
* 表单形式

  >(手机号)mobile: string  
  >(密码)password: string  

* json格式  
  ```
  {
    "mobile": "string",
    "password": "string"
  }
  ```

#### 返回值  
* 成功  
```
  {
    "code"：0,
    "message": "success",
    "data": {
      "token": "33a644c642bfae094ff44698cccadc60"
      "user": {
        "id": 123456,
        "name": "abcd",
        "mobile": "13312341234",
        "display_name": "ABCD"
      }
    }
  }
```
* 失败  
```
  {
    "code"：-1,
    "message": "something is wrong",
    "data": {} // optional
  }
```

### 登出/user/signout 

#### 方法: POST
支持以下两种方式登出
* 登出信息以表单形式提交
* 登出信息使用json格式在POST body中提交

#### 参数: 
* 表单形式

  >(手机号)mobile: string  
  >(信令)token: string  

* json格式  
  ```
  {
    "mobile": "string",
    "token": "string"
  }
  ```

#### 返回值  
* 成功  
```
  {
    "code"：0,
    "message": "success",
    "data": {} // optional
  }
```
* 失败  
```
  {
    "code"：-1,
    "message": "something is wrong",
    "data": {} // optional
  }
```

====
>PS:目前登录相关的API设计，安全等级不高，后续会改进增强安全等级  
> 参考资料:  
  > * [1](http://blog.csdn.net/newjueqi/article/details/44062849)
  > * [2](http://blog.csdn.net/newjueqi/article/details/44154791)
  > * [3](http://blog.csdn.net/newjueqi/article/details/44177063)