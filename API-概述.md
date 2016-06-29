## API设计概述
Growler开源项目的API采用RESTful风格，严格遵守RESTful风格实现。

## RESTful介绍
Representational State Transfer，简称REST，是Roy Fielding博士在2000年他的博士论文中提出来的一种软件架构风格。  
REST比较重要的点是**资源**和**状态转换**。
* **资源**，就是网络上的一个实体，或者说是网络上的一个具体信息。它可以是一段文本、一张图片、一首歌曲、一种服务，总之就是一个具体的实在。
* **"状态转换"**，则是把对应的HTTP协议里面，四个表示操作方式的动词分别对应四种基本操作：

  * GET，用来浏览(browse)资源
  * POST，用来新建(create)资源
  * PUT，用来更新(update)资源
  * DELETE，用来删除(delete)资源

  不常用动词：
  * PATCH（UPDATE）：在服务器更新资源（客户端提供改变的属性）。
  * HEAD：获取资源的元数据。
  * OPTIONS：获取信息，关于资源的哪些属性是客户端可以改变的。
![](https://github.com/little-sparkle/growler/blob/gh-pages/doc/static/images/restful.png)

## HTTP状态码（Status Codes）
* 200 OK - [GET]：服务器成功返回用户请求的数据，该操作是幂等的（Idempotent）。
* 201 CREATED - [POST/PUT/PATCH]：用户新建或修改数据成功。
* 202 Accepted - [*]：表示一个请求已经进入后台排队（异步任务）
* 204 NO CONTENT - [DELETE]：用户删除数据成功。
* 400 INVALID REQUEST - [POST/PUT/PATCH]：用户发出的请求有错误，服务器没有进行新建或修改数据的操作，该操作是幂等的。
* 401 Unauthorized - [*]：表示用户没有权限（令牌、用户名、密码错误）。
* 403 Forbidden - [*] 表示用户得到授权（与401错误相对），但是访问是被禁止的。
* 404 NOT FOUND - [*]：用户发出的请求针对的是不存在的记录，服务器没有进行操作，该操作是幂等的。
* 406 Not Acceptable - [GET]：用户请求的格式不可得（比如用户请求JSON格式，但是只有XML格式）。
* 410 Gone -[GET]：用户请求的资源被永久删除，且不会再得到的。
* 422 Unprocesable entity - [POST/PUT/PATCH] 当创建一个对象时，发生一个验证错误。
* 500 INTERNAL SERVER ERROR - [*]：服务器发生错误，用户将无法判断发出的请求是否成功。