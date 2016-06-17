### 为什么集成第三方SDK或投放到应用商店
1. 第三方SDK不稳定，不知道什么时候就不支持了，比如umeng。
2. 应用商店太多，而且很大的用户是司机，为了装app可能还需要先下载某个应用商店。

### 请求更新 /ota/update

#### 方法: POST

#### 参数(json格式): 
  ```
  {
    "platform": "string",
    "identification": "string", // android: package name, iOS: app name
    "version_name": "string",
    "version_code": int
  }
  ```

#### 返回值  
* 成功  
```
  {
    "code"：0,
    "message": "success",
    "data": {
      "update_log": "string",
      "version_name": "string",
      "version_code": int,
      "is_force": bool,
      "size": long,
      "url": "string",
      "md5": "string"
    }
  }
```
* 失败  
```
  {
    "code"：-1,
    "message": "no update"
  }
```