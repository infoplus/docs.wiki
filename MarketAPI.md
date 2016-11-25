# 概述：
* 请首先使用OAuth2协议获取access_token
* 所有返回值格式参见[Response](InfoPlusAPI#data-types)定义
* 传入参数必须使用URI Query或Form-Encoded Body的参数方式，具体可参考RFC6750的[section-2.2](https://tools.ietf.org/html/rfc6750#section-2.2)和[section-2.3](https://tools.ietf.org/html/rfc6750#section-2.3)


# API 1.1 
```ruby
GET /apps @returns Response<App> @scope "market_apps"
```
* App结构定义：
```javascript
{
    "id":{guid},               // 无意义的唯一id
    "name":{string},           // 应用名
    "tags":{string},           // 标签，逗号分割，无空格
    "description":{string},    // 描述
    "icon":{url},              // 图标URL
    "created":{long},          // 创建时间
    "updated":{long},          // 上传时间
    "currentVersion":{Version} // 当前发布版本
}
```
* Version结构定义：
```javascript
{
    "id":{guid},               // 无意义的唯一id
    "version":{string},        // 版本号
    "created":{long},          // 创建时间
    "updated":{long},          // 上传时间
    "released":{long},         // 发布时间，未发布版未空
    "configuration":{string},  // 配置信息
    "source":{url-safe base64 string}  // URL-SAFE的BASE-64编码的源代码
}

```
* {url-safe base64 string}: 参考：[RFC4648](https://tools.ietf.org/html/rfc4648#section-5)
* 所有时间类型为long，即[Unix时间戳](https://en.wikipedia.org/wiki/Unix_time)
* 返回所有的发布状态的应用列表，不包括currentVersion信息

# API 1.2 
```ruby
GET /app/{id} @returns Response<App> @scope "market_download"
```
* 返回id为{id}的应用详情，以及发布版Version的信息。

# API 1.3 
```ruby
POST /app @returns Response<App> @scope "market_publish"
```
* 上传一个应用，参数： 

| Parameter | Type  |  Description   | 
|----------:|:------|:---------------|
| name	  | string | 名称
| tags	  | string | 可为空
| description	  | string | 可为空
| version	  | long   | UNIX时间戳
| configuration	  | string | 可为空
| icon	  | {url-safe base64 string}  | 可为空
| source  | {url-safe base64 string}  | 源代码

# API 1.4 
```ruby
PUT /app/{id} @returns Response<App> @scope "market_upload"
```

* 更新或上传新版本，参数同1.3。
* 根据id定位到app数据，检查发布人是否相同（否则报无权限），更新app内容
* 对比version和现有的所有app的所有version，相同则更新，否则增加新版本

# API 1.5 
```ruby
DELETE /app/{id} @returns Response<App> @scope "market_upload"
```
* 参数 version
* 确保调用者身份相同
* disable指定版本，当所有版本disable时，disable整个应用。