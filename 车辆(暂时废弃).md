## 获取车辆信息 /car/info [GET]

#### 请求参数
* 表单形式

  >(用户id)user_id: int  
  >(用户信令)token: string  
  >(车辆id)car_id: int 

#### 返回值  

* 成功  
```
  {
    "code"：0,
    "data": {
      "auto": {                    // object(NULL) 承运车辆
        "auto_id": 1234,           // int 车辆id
        "auto_type": 1,            // int 车辆类型1出租车   2顺风车
        "auto_number": "京N 12345", // string 车牌号码
        "lat": 123.123,             // double 车辆纬度
        "lng": 123.123              // double 车辆经度
      }
    }
  }
```

## 查询周围车辆 /car/radar [GET]

#### 请求参数
* 表单形式

  >(用户id)user_id: int  
  >(用户信令)token: string  
  >(当前纬度)latitude: double 
  >(当前经度)longitude: double 
  >(范围)radius: double 
  >(数量)auto_count: int 
  >(排序规则)order_by: string  
  >(车辆类型)car_type: int 

#### 返回值  
* 成功  
```
  {
    "code"：0,
    "message": "success",
    "data": {
      autos: [
        {                    // object(NULL) 承运车辆
          "auto_id": 1234,           // int 车辆id
          "auto_type": 1,            // int 车辆类型1出租车   2顺风车
          "auto_number": "京N 12345", // string 车牌号码
          "lat": 123.123,             // double 车辆纬度
          "lng": 123.123              // double 车辆经度
        },
        ...
      ]
    }
  }
```