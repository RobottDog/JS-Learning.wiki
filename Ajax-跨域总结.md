## JSONP
- 一般会使用 jquery 等对 jsonp 进行了封装的类库
- 利用 <script> 脚本的跨域能力

## CORS
### 简单请求&非简单请求
- 请求方法为： GET、POST、HEAD
- HTTP的头信息不超过以下几种字段：
  * Accept
  * Accept-Language
  * Content-Language
  * Last-Event-Id
  * Content-Type(只限于三个值application/x-www-form-urlencoded、 multipart/form-data、text/plain)
- 非简单请求先发出预检请求（OPTIONS）, 成功后再发出跨域请求

### 代理请求方式解决跨域问题
- 前端 ajax 请求的是本地接口
- 本地代理接收到请求后，向实际的接口请求数据，再将数据返回给前端
- 一般使用 node.js 即可代理
