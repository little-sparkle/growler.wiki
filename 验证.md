### 描述
在growler中，user有多种角色，比如乘客，司机，调度这（某些特殊需求人工调度）等。所以需要用户在注册后，再去选择并验证自己的身份。  
这样做的好处是可以与用户管理业务逻辑解耦，互不影响，角色管理的业务逻辑可以随意扩展和修改。

### 验证: /validate/
#### 方法: 表单POST(Content-Type=multipart/form-data;)

#### 参数:  

  >(手机号)mobile: string  
  >(信令)token: string  
  >(角色)role: string(server 预设)  
  >(身份认证照片)id_picture: string  
  >(驾照认证照片)driver_license_picture: string  
  >(车辆证件认证照片)car_license_picture: string  
  >(车辆认证照片)car_picture: string  

#### 返回结果
* 成功  
```
  {
    "code"：0,
    "message": "success",
    "data": {
      "validation_id": "33a644c642bfae094ff44698cccadc60" // 使用validation_id 去查询验证结果
    }
  }
```
* 失败  
```
  {
    "code"：-1,
    "message": "something is wrong",
    "data": {}
  }
```

### 验证结果: /validation/

#### 方法: POST
支持以下两种方式注册
* 以表单形式提交
* 使用json格式在POST body中提交

#### 参数: 
* 表单形式

  >(手机号)mobile: string  
  >(信令)token: string  
  >(查询ID)validation_id: string  

* json格式  
  ```
  {
    "mobile": "string",
    "token": "string",
    "validation_id": "string"
  }
  ```  

#### 返回结果
* 验证成功  
```
  {
    "code"：0,
    "message": "success",
    "data": {
      "validation_time": long  // timestamp
    }
  }
```
* 验证中  
```
  {
    "code"：1,
    "message": "",
    "data": {}
  }
```
* 失败  
```
  {
    "code"：-1,
    "message": "something is wrong",
    "data": {}
  }
```