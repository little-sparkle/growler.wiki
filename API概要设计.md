## API协议
* 普通接口用http
* 带有敏感信息接口用https，比如登录，支付

## API版本(二选一)
* 在url中带入版本号:https://api.example.com/version/
* 在JSON格式的请求数据中带有version字段:
  <pre><code>{
      ...,
      version: 1,
      ...
  }</code></pre>

## API路径

## API过滤参数
常用过滤参数：
* ?limit=10：指定返回记录的数量
* ?offset=10：指定返回记录的开始位置。
* ?page=2&per_page=100：指定第几页，以及每页的记录数。
* ?sortby=name&order=asc：指定返回结果按照哪个属性排序，以及排序顺序。
* ?type=1：指定筛选条件

## API返回值结构
<pre><code>{
    code：0/-x, // 0表示成功，-x表示失败
    message: "success", // 返回值代表的文字信息
    version: 1, // optional
    data: { key1: value1, key2: value2, ... }
}</code></pre>