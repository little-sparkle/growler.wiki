## (done)请求用车 /order/request/now [POST]

##### 请求参数
* 表单形式

  >(用户id)user_id: int  
  >(用户信令)token: string  
  >(用车类型: 1出租车, 2快车)car_type: int
  >(当前纬度)src_latitude: double  
  >(当前经度)src_longitude: double  
  >(目的地纬度)dest_latitude: double  
  >(目的地经度)dest_longitude: double  
  >(用车方式:1实时, 2预约)type: int  
  >(用车时间)timestamp: long  


#### 返回值  
* 成功  
```
  {
    "code"：0,
    "data": {}
  }
```

## 司机确认派单 /order/driver/confirm [POST]

  TODO: 二期增加司机确认环节

#### 请求参数
* 表单形式

  >(用户id)user_id: int  
  >(用户信令)token: string  
  >(订单id)order_id: int
  >(接单时间)timestamp: long  

#### 返回值  
* 成功  
```
  {
    "code"：0,
    "data": {}
  }
```

## 司机拒绝派单 /order/driver/refuse [POST]

  TODO: 二期增加司机确认环节

#### 请求参数
* 表单形式

  >(用户id)user_id: int   
  >(用户信令)token: string  
  >(订单id)order_id: int
  >(接单时间)timestamp: long  

#### 返回值  
* 成功  
```
  {
    "code"：0,
    "data": {}
  }
```

## (done)获取订单信息 /order/info [GET]

#### 请求参数
* 表单形式

  >(用户id)user_id: int  
  >(用户信令)token: string  
  >(订单id)order_id: int


#### 返回值  
* 成功  
```
  {
    "code"：0,
    "data": {
      "order": {
        "order_id": 1234,                    // int 订单id
        "status_code": 1,                    // int 订单状态码
        "status_description": "已经接单",      // string 状态描述
        "create_time": 1234566,              // long 创建时间
        "type: 1,                            // int 用车状态: 预约用车/立即用车
        "use_time": 123456,                  // long 用车时间
        "from_lat": 123.123,                 // double 开始地点的维度
        "from_lng": 123.123,                 // double 开始地点的经度
        "to_lat": 123.123,                   // double 到达地点的维度
        "to_lng": 123.123,                   // double 到达地点的经度
        "rate_driver": 45,                   // int(NULL) 对司机的评分
        "rate_customer": 50,                 // int(NULL) 对乘客的评分 
        "route_path": "http://xxx.com/path", // string(NULL) 路径经纬度文件地址
        "guess_price": 1234,                 // int(NULL) 预计车费
        "guess_distance": 3000,             // int(NULL) 预计里程
        "real_distance": 1222,               // int(NULL) 实际里程
        "due_price": 2800,                   // int(NULL) 应付金额
        "discount_price": 100,               // int(NULL) 折扣金额
        "real_price": 2700,                  // int(NULL) 实际付款金额
      },

      "driver": {                // object(NULL) 承运司机
        "user_id": 123,          // int 司机id
        "nickname": "张师傅",     // string 司机称呼
        "mobile": "13399992222", // string 司机手机号
        "lat": 123.123,          // double 司机当前纬度
        "lng": 123.123           // double 司机当前经度
      },

      "customer": {              // object 乘客
        "user_id": 123,          // int 司机id
        "nickname": "和平",       // string 乘客称呼
        "mobile": "13399992222", // string 司机手机号
        "lat": 123.123,          // double 乘客当前维度
        "lng": 123.123           // double 乘客当前经度
      },

      "car": {                    // object(NULL) 承运车辆
        "car_id": 1234,           // int 车辆id
        "car_type": 1,            // int 车辆类型1出租车   2顺风车
        "car_number": "京N 12345" // string 车牌号码
      },

      "customer_coupon": {         // obejct(NULL) 乘客的优惠劵
        "customer_coupon_id": 123, // int 优惠劵id
        "name": "折扣卡",           // string 优惠券名称
        "value": "90%"             //  string 优惠值
      }
      
    }
  }
```

## (done)司机-到达乘车地点 /order/dirver/arrived [POST]

#### 请求参数
* 表单形式

  >(司机id)user_id: int  
  >(用户信令)token: string  
  >(订单id)order_id: int
  >(开始时间)timestamp: long  

#### 返回值  
* 成功  
```
  {
    "code"：0,
    "data": {}
  }
```

## (done)司机-开始行程 /order/dirver/start [POST]

#### 请求参数
* 表单形式

  >(司机id)user_id: int  
  >(用户信令)token: string  
  >(订单id)order_id: int
  >(开始时间)timestamp: long  

#### 返回值  
* 成功  
```
  {
    "code"：0,
    "data": {}
  }
```

## (done)司机-运单结束 /order/driver/finish [POST]

#### 请求参数
* 表单形式

  >(司机id)user_id: int  
  >(用户信令)token: string  
  >(订单id)order_id: int
  >(结束时间): timestamp

#### 返回值  
* 成功  
```
  {
    "code"：0,
    "data": {}
  }
```

## (done)司机-暂停运单 /order/driver/pause [POST]

#### 请求参数
* 表单形式

  >(司机id)user_id: int  
  >(用户信令)token: string  
  >(订单id)order_id: int
  >(暂停时间)timestamp: long  

#### 返回值  
* 成功  
```
  {
    "code"：0,
    "data": {}
  }
```

## (done)司机-恢复暂停运单 /order/driver/restart [POST]

#### 请求参数
* 表单形式

  >(司机id)user_id: int  
  >(用户信令)token: string  
  >(订单id)order_id: int
  >(暂停时间)timestamp: long  


#### 返回值  
* 成功  
```
  {
    "code"：0,
    "data": {}
  }
```

## (done)司机-取消运单 /order/driver/cancel [POST]

#### 请求参数
* 表单形式

  >(用户id)user_id: int  
  >(用户信令)token: string  
  >(订单id)order_id: int
  >(取消时间)timestamp: long  
  >(取消原因码)reason_code: int
  >(取消原因描述)reason_description: string

#### 返回值  
* 成功  
```
  {
    "code"：0,
    "data": {}
  }
```

## (done)乘客-取消运单 /order/customer/cancel [POST]

#### 请求参数
* 表单形式

  >(用户
  id)user_id: int  
  >(用户信令)token: string  
  >(订单id)order_id: int
  >(取消时间)timestamp: long  
  >(取消原因码)reason_code: int
  >(取消原因描述)reason_description: string

#### 返回值  
* 成功  
```
  {
    "code"：0,
    "data": {}
  }
```

## 给司机评价 /order/rate [POST]

#### 请求参数
```
FieldParameter user_id[string]
FieldParameter token[string]
FieldParameter order_id[string]
FieldParameter star[int] // 0, 10, 20, 30, 40, 50
```

#### 返回值  
* 成功  
```
  {
    "code"：0,
    "data": {}
  }
```
