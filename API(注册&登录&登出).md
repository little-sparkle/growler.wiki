# 注册 /user/signup

## 方法: POST
支持一下两种方式注册
* 注册信息以表单形式提交
* 注册信息使用json格式在POST body中提交

## 参数: 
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

## 返回值  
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