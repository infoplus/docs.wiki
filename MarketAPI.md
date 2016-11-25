# 概述：
* 请首先使用OAuth2协议获取access_token
* 所有返回值格式参见[Response](InfoPlusAPI#data-types)定义
* 传入参数必须使用URI Query或Form-Encoded Body的参数方式，具体可参考RFC6750的[section-2.2](https://tools.ietf.org/html/rfc6750#section-2.2)和[section-2.3](https://tools.ietf.org/html/rfc6750#section-2.3)


# API 1.1 
```ruby
GET /apps @returns Response<App> @scope "market_apps"
```
* 返回所有的VersionReleased不为空的（发布状态的）应用列表，不包括版本信息

# API 1.2 
```ruby
GET /app/{id} @returns Response<App> @scope "market_download"
```
* 返回id为{id}的应用详情，以及 VersionReleased 对应的应用版本信息。

# API 1.3 
```ruby
POST /app @returns Response<App> @scope "market_publish"
```
* 上传一个应用，参数： 
 * name：{string}
 * tags：{string}
 * description：{string}
 * icon：{url-safe base64 string} 
 * version：{long}，对应前面提到的 VersionTimestamp
 * configuration：{string}
 * source：{url-safe base64 string} 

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