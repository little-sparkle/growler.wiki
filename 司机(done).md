## (done)申请成为司机 /driver/apply [POST]

#### 请求参数
* 表单形式

  >(用户id)user_id: int  
  >(用户信令)token: string  
  >(真实姓名)realname: string  
  >(身份证号)idcard_number: string  
  >(驾驶证类型)license_type: string  
  >(驾驶证编号)licence_number: string  
  >(驾驶证注册日期)licence_register_date: string  
  >(驾驶证到时间)licence_due_date: string  
  >(车牌号码)car_number: string  
  >(车辆品牌)car_brand_id: int  
  >(车型)car_serie_id: int  
  >(车辆上牌日期)car_register_date: string  
  >(行驶证照片)vehicle_license_pic: form-data  
  >(身份证照片)idcard_pic: form-data  
  >(驾驶证照片)driving_license_pic: form-data  
  >(人车合影)group_photo: form-data  

#### 返回值  
* 成功  
```
  {
    "code"：0,
    "data": {}
    }
  }
```

## (done)获取详细信息 /driver/info [GET]

#### 请求参数
* 表单形式

  >(用户id)user_id: int  
  >(用户信令)token: string  

#### 返回值  
* 成功  
```
  {
    "code"：0,
    "data": {
      "driver": {
        "user_id": 1234,                                // int 司机id
        "realname": "张三",                              // string(NULL) 司机真实姓名
        "mobile": "13355556666",                        // string 司机电话号码
        "thumb": "http://abc.com/123.png",              // string(NULL) 司机头像地址
        "create_time": 1234567890,                      // int 账号创建时间
        "lat": 123.123,                                 // double(NULL) 当前纬度
        "lng": 123.123,                                 // double(NULL) 当前经度
        "loc_report_time": 123456,                      // long(NULL) 位置上报时间
        "driver_type": 1,                               // int 司机类型 出租车司机/快车司机
        "rate": 48,                                     // int 司机评分 1~50

        "driving_license_type": "A1",                   // string(NULL) 驾驶证类型
        "driving_license": "xxxxx",                     // string(NULL) 驾驶证号
        "driving_license_reg_date": "2015-06-01",       // string(NULL) 驾驶证注册日期
        "driving_license_pic": "http://xx.com/abc.png", // string(NULL) 驾驶证照片
        "idcard_number": "123123123",                   // string(NULL) 驾驶证号码
        "idcard_pic": "http://xx.com/abc.png",          // string(NULL) 身份证号码
        "register_time": 1234567890,                    // long(NULL) 申请成为司机时间
        "register_status": 1,                           // int(NULL) 申请状态, 是否通过申请
        "register_fail_reason": "xxx",                  // string(NULL) 申请失败原因
        "order_count": 100,                             // int 接到的订单数量
        "order_success_count": 30,                      // int 完成订单数量
        "is_online": 1,                                 // int 是否在线 1在线 0不在线
      },

      "car": {                              // object(NULL) 司机的车辆
        "car_id": 2123,                     // int 车辆id
        "car_number": "京N12345",           // string(NULL) 车牌号码
        "vehicle_license_pic": "http://..."  // string(NULL) 行驶证图片

      },

      "car_brand": {          // object(NULL) 车辆品牌
        "car_brand_id": 2123, // int 品牌id
        "name": "三菱"         // string(NULL) 品牌名称
      },
      "car_serie": {          // object(NULL) 车型
        "car_serie_id": 2123, // int 车型id
        "name": "战神"         // string(NULL) 车型名称
      }
    }
  }
```

## (done)上线 /driver/online [POST]

#### 请求参数
* 表单形式

  >(用户id)user_id: int  
  >(用户信令)token: string  

#### 返回值  
* 成功  
```
  {
    "code"：0,
    "data": {}
  }
```

## (done)下线 /driver/offline [POST]

#### 请求参数
* 表单形式

  >(用户id)user_id: int  
  >(用户信令)token: string  

#### 返回值  
* 成功  
```
  {
    "code"：0,
    "data": {}
  }
```

## (todo)查询周围车辆 /driver/radar [GET]

#### 请求参数
* 表单形式

  >(用户id)user_id: int  
  >(用户信令)token: string  
  >(当前纬度)latitude: double 
  >(当前经度)longitude: double 
  >(范围,千米)radius: double 
  >(数量)car_count: int 
  >(车辆类型)car_type: int 

#### 返回值  
* 成功  
```
  {
    "code"：0,
    "message": "success",
    "data": {
      cars: [
        {                    // object(NULL) 承运车辆
          "car_id": 1234,           // int 车辆id
          "car_type": 1,            // int 车辆类型1出租车   2顺风车
          "car_number": "京N 12345", // string 车牌号码
          "lat": 123.123,             // double 车辆纬度
          "lng": 123.123,              // double 车辆经度
          "distance": 21           // int 与给出位置的距离  单位：米
        },
        ...
      ]
    }
  }
```

## 获取司机评价 /driver/rate [GET]

#### 请求参数
```
QueryParameter user_id[string],
QueryParameter token[string],
QueryParameter driver_id[string]
QueryParameter page_count[int]
QueryParameter index[int]
```

#### 返回值  
* 成功  
```
  {
    "code"：0,
    "data": {
      "star": 0.0 ~ 5.0,
      "comment": [
        "comment1",
        "comment2",
        "comment3"
      ]
    }
  }
```

## 给司机评价 /driver/rate [POST]

#### 请求参数
```
FieldParameter user_id[string]
FieldParameter token[string]
FieldParameter driver_id[string]
FieldParameter order_id[string]
FieldParameter star[float]
FieldParameter comment[string]
```

#### 返回值  
* 成功  
```
  {
    "code"：0,
    "data": {}
  }
```
* 失败  
```
  {
    "code"：-1,
    "data": {} // optional
  }
```

## 更新详细信息 /driver/update [POST]

#### 请求参数
```
QueryParameter driver_id[string]
QueryParameter token[string]
// TBD
```

#### 返回值  
* 成功  
```
  {
    "code"：0,
    "data": {}
  }
```