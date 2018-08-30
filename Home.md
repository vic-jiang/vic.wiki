# RESTful

## 1.请求

### uri定义使用名词，但不使用动词去定义api行为

uri用于标识资源的领域，而api具体的行为则由http method定义

常用的http method 与 api行为对应关系如下

| Resource\method | GET-read | POST-create                     | PUT-update | DELETE   |
| --------------- | -------- | ------------------------------- | ---------- | -------- |
| /cars           | 返回一个车的列表 | 新增一辆车                           | 批量更新一批汽车   | 删除全部汽车   |
| /cars/711       | 返回一辆特定的车 | 不支持这种操作Method not allowed (405) | 更新一辆特定的车   | 删除一辆特定的车 |

在uri中不使用动词去描述api的行为，下面例子是反例:

```
/getAllCars
/createNewCar
/deleteAllRedCars
```

### 使用复数名词描述资源

在网上的RESTful best practice都有相关的描述

> Do not mix up singular and plural nouns. Keep it simple and use only plural nouns for all resources.

```
/cars instead of /car
/users instead of /user
/products instead of /product
/settings instead of /setting

```


### 使用子资源描述关系

如果api的资源描述的是若干个资源之间的关系，可以在uri上体现，如：

```
GET /cars/711/drivers/ 返回一个711车的司机列表
GET /cars/711/drivers/4 返回711车的4号司机
```

### 资源命名尽量简单并且表示一个独立的意思

如果资源的命名确实比较复杂，由多个单词组成，使用snake-case，而不使用camel-case，用英文减号 -，如/investment-advisor.

有研究表明，在可读性的比较上，snake-case比camel-case要高20%

> Based on an [eye tracking study on camelCase and snake_case](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?tp=&arnumber=5521745) ([PDF](http://www.cs.kent.edu/~jmaletic/papers/ICPC2010-CamelCaseUnderScoreClouds.pdf)) from 2010, **snake_case is 20% easier to read than camelCase**! That impact on readability would affect API explorability and examples in documentation.

### search list
> Searching: Sometimes basic filters aren't enough and you need the power of full text search. Perhaps you're already using ElasticSearch or another Lucene based search technology. When full text search is used as a mechanism of retrieving resource instances for a specific type of resource, it can be exposed on the API as a query parameter on the resource's endpoint. Let's say q. Search queries should be passed straight to the search engine and API output should be in the same format as a normal list result.
Combining these together, we can build queries like:
GET /tickets?sort=-updated_at - Retrieve recently updated tickets
GET /tickets?state=closed&sort=-updated_at - Retrieve recently closed tickets
GET /tickets?q=return&state=open&sort=-priority,created_at - Retrieve the highest priority open tickets mentioning the word 'return'

搜索条件直接通过url query param 传递。

### 常用的查询可以使用别名
> To make the API experience more pleasant for the average consumer, consider packaging up sets of conditions into easily accessible RESTful paths. For example, the recently closed tickets query above could be packaged up as GET /tickets/recently_closed

一些固定的，并且常用的查询可以不使用query param指定查询条件。而包装一个特定查询条件的api。





## 2.返回

### 默认返回application/json

### 返回格式应使用固定格式包装(envelope)

尽管在网上有很多的RESTful design都指出除非必要（需要跨域而使用jsonp或者客户端不支持使用http headers），不要包装返回的数据。

> There are a couple of justifications for doing this - it makes it easy to include additional metadata or pagination information, some REST clients don't allow easy access to HTTP headers & [JSONP](http://en.wikipedia.org/wiki/JSONP)requests have no access to HTTP headers. However, with standards that are being rapidly adopted like [CORS](http://www.w3.org/TR/cors/) and the [Link header from RFC 5988](http://tools.ietf.org/html/rfc5988#page-6), enveloping is starting to become unnecessary.
>
> There are 2 situations where an envelope is really needed - if the API needs to support cross domain requests over JSONP or if the client is incapable of working with HTTP headers.

但我认为，返回固定包装结构，还是有好处的：

#### 前端更容易处理

可以处理一些公共的业务，如相同的响应code，而不需要每次先判断是否有code这个node

#### 后端对api返回变更时更灵活,更容易扩展

如api本来返回一个array，如果没有包装，以后需要返回新字段的时候，则api变成返回一个object，前端需要做额外的兼容处理：

[] -> {array:[],expired:1111}

### 返回格式

#### 成功返回

```javascript
{
"code" : "1",
"data" : {}
}
```

data 固定使用object也是出于扩展性的考虑

#### 异常返回

```javascript
{
  "code" : “invalid_token”,
  "message" : "可以用人类语言对异常的描述，可以展示给用户"
}
```

使用特定code可以隐藏业务异常,可以数字或者简要英文描述，但不应该向外界暴露具体异常原因，只应该方便内部开发人员排查问题或前端针对特定code作特殊处理。

#### 时间格式

- 存储和交互统一使用 unix time 时间戳格式

- 精度支持到毫秒

- 格式：数字

  ​

#### 字段格式

多个单词组成一个字段名的情况，使用snake-case(下划线)格式。最重要的是不能snake-case与camel-case混用！

### 常见 HTTP 状态码

#### 2×× Success

- 200 OK - [GET]：服务器成功返回用户请求的数据，该操作是幂等的（Idempotent）。
- 201 CREATED - [POST/PUT/PATCH]：用户新建或修改数据成功。
- 202 Accepted - [*]：表示一个请求已经进入后台排队（异步任务）
- 204 NO CONTENT - [DELETE]：用户删除数据成功。

#### 3×× Redirection

- 300 Multiple Choices
- 301 Moved Permanently
- 302 Found

#### 400 INVALID REQUEST - [POST/PUT/PATCH]：用户发出的请求有错误，服务器没有进行新建或修改数据的操作，该操作是幂等的。

- 401 Unauthorized - [*]：表示用户没有权限（令牌、用户名、密码错误）。
- 403 Forbidden - [*] 表示用户得到授权（与401错误相对），但是访问是被禁止的。
- 404 NOT FOUND - [*]：用户发出的请求针对的是不存在的记录，服务器没有进行操作，该操作是幂等的。
- 406 Not Acceptable - [GET]：用户请求的格式不可得（比如用户请求JSON格式，但是只有XML格式）。
- 410 Gone -[GET]：用户请求的资源被永久删除，且不会再得到的。
- 422 Unprocesable entity - [POST/PUT/PATCH] 当创建一个对象时，发生一个验证错误。

#### 5×× server error

- 500 INTERNAL SERVER ERROR - [*]：服务器发生错误，用户将无法判断发出的请求是否成功。



### http status or api error code

api对前端返回状态异常主要可以通过

1. http status
2. api 返回body中包含的code

我是这样理解的，http status 的 4xx、5xx表达的是api系统级的异常，如输入参数格式错误、授权失败、数字签名验证错误、系统服务异常如oom等。

而api error code 应该是业务上的异常，如获取验证码超过次数限制等。服务本身是可用的，但是出于业务逻辑上的处理，需要返回前端一个特定的状态。

因为各人理解不同，我认为这个需要大家讨论一下，才能约定出使用在什么场景下应该使用怎么样的响应。

## 3.维护

### 版本

api的管理维护可以增加版本，方便日后对api的升级，对老版本api的兼容，以及对过时api的废除。

有一个讨论，是关于api的版本号应该放在http headers 还是直接放在url上。

> There are mixed opinions around whether an [API version should be included in the URL or in a header](http://stackoverflow.com/questions/389169/best-practices-for-api-versioning). Academically speaking, it should probably be in a header. However, the version needs to be in the URL to ensure browser explorability of the resources across versions 

我也是赞成放在url上，这样能更直观，也更方便对api做一些监控。



### 文档

- api在日常迭代中，如果输入输出发生变化，但又未至于需要升级api的版本时，则一定要在api文档中保持与代码的同步。

- 变更的历史应该保留，最好与文档的版本管理可以关联在一起。

- 在文档中应该记录api负责人以及调用者，在api变更可能会影响调用者，应该及时通知。

  ​

## 4.代码

### 避免直接使用原生json对象处理

应该避免直接操作JSONObject这样的json 对象。尽管这样操作的灵活性和便捷性时很高的，例如：某些情况下，需要对json做简单的加工时，可以只需要对json node做添加、修改、删除就可以了。

但是缺点也是很明显的:

1. 可读性不好，由于是直接操作jsonobject，所以开发人员可能不清楚，当前jsonobject已经对哪些字段作了处理，甚至当前对象有哪些字段都需要仔细阅读代码上下文以及文档才能清楚。
2. 可维护性不好，出问题需要排查的时候，要定位字段值的赋值位置就比转换成java bean来处理麻烦得多。

所以在处理json时，应该先将json转成java bean。对java bean处理业务逻辑后，直接输出。spring mvc支持将java bean 字段转换成 json str输出到前端。

