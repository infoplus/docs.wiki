# Table of Contents
1. [Glossary](#glossary)
2. [InfoPlus APIs](#infoplus-apis)
  1. [User API](#1x-user-api)  
  2. [Task API](#2x-task-api)  
  3. [Task Execution API](#3x-task-execution-api) 
  4. [Admin API](#4x-admin-api)   
  5. [Triple API](#5x-triple-api)   
  6. [System API](#6x-system-api)   
  7. [Authorize API](#7x-authorize-api)   
  8. [Stats API](#8x-stats-api)   
  9. [Push API](#push-api-long-polling)   
  10. [Messenger API](#messenger-api)   
3. [Platform APIs](#platform-apis)
  1. [Enterprise API](#enterprise-api)   
  2. [Notification API](#notification-api)   
  3. [File API](#file-api)   
  4. [Task Integration API](#task-integration-api)   

# Glossary
InfoPlus official APIs for Workflow & InfoPlus Apps developers.

## General
* App：应用，分三种，后面详述  
* Process：流程的一个实例（instance），有唯一的流水号  
* Task：一个具体的任务，可被一个或多个用户办理，一个task仅能被办理一次  
* Enterprise: 一个企业（或租户），参见 <https://en.wikipedia.org/wiki/Multitenancy>
* Triple (User, Dept, Post): 企业架构三要素（用户、院系、岗位）的三元组；Triple作为权限信息，标记用户在企业中的位置（Position:[Dept:Post]）  

## OAuth2
* 如无特殊说明，InfoPlus的API均使用OAuth2 <http://oauth.net/2/> 协议保护  
* 调用API必须拥有一个合法的App身份（appId + secret）  
* OAuth2支持4种授权方式（如下），InfoPlus仅支持第1，2，4种   
** Authorization Code  
** Implicit   
** Resource Owner Password Credentials    
** Client Credentials  
* 第1，2种授权方式获得的Token称为User Token；第4种称为System Token  
* 不同的API支持不同类型的Token，用u/s区别  

## Apps 

App分为三种类型： 

| Type        | Enterprise  | Project | Explain | 
|:------------|:------------|:--------|:--------|
| Global      | null        |  null   | 全局应用，不隶属于任何企业或工作流项目，如TaskCenter |
| Enterprise  | tenantId    |  null   | 企业应用，隶属于特定租户，用于和企业那个各种系统集成  |
| Workflow    | tenantId    |  code   | 工作流应用，即一个流程，典型应用如一个Messenger     |

# InfoPlus APIs

## Versions  
* By evolution
InfoPlus当前API版本是v2，但部分v1的API依然支持。如无特殊说明，本文档后面提及的api均为v2版  
* By mode  
InfoPlus API同时提供两个语法上完全一致的版本：  
v2和v2d，区别是：v2针对的流程数据是正式数据；v2d针对的流程数据是beta数据  

## Data Types

* Object
如无特殊说明，所有调用采用RESTful风格；复杂对象的数据格式使用JSON表示。比如：

```javascript
{
    "id": "a55a00cc-164f-11e5-b54f-deb2e04cda62"
    "name": "Jinbo Du",
    "uri": "https://marstone.net/",
    "account": "marstone",
    "enterprise":
    {
        "id":"a55a2408-164f-11e5-b54f-deb2e04cda62",
        "name":"Marstone Studio"
    }
}
```

* 一些通用说明：
  * 所有对象id使用GUID, 但一些外部数据结构可能拥有自己主键类型  
  * 所有对象的通用属性，除id外，还有name、uri、tags、description，但均可能为空  
  * 所有时间类型使用long型，即[Unix时间戳](https://en.wikipedia.org/wiki/Unix_time)：到UTC 1970年1月1日的秒数  

* Response&lt;T&gt;
所有接口
如无特殊说明，所有的接口返回值均为Response范型。  
类型描述：
```javascript
{
    "errno": {int},        // 错误代码，仅0表示成功
    "error": {string},     // 人可读的错误信息，内容会随HTTP头的Accept-Language而异
    "total": {int},        // 当分页有效时，此字段给出所有数据的总数（可能比entities.length大）；否则为0
    "entities": [ {T} ]    // 真正的返回数据。当返回的数据不是列表时，请访问entities[0]
}
```

## Scopes
此处不再集中给出所有的scope列表，请参见每个API后面的说明


## 1.x User API

| Id       | Method | EndPoint |  Scope   | Token | Description    |
|:---------|:-------|:---------|:---------|:------|:---------------|
| 1.1(s)   | GET    | /me/profile   | profile      |u/s | 获取用户信息
| 1.2(s)   | POST   | /me/profile   | profile_edit |u/s | 修改用户偏好
| 1.3(5.9s)| GET    | /me/positions | triple       |user| 获取用户岗位

* 注意：形如1.1(s)格式的Id表示此API可同时支持user和sys两种token，但事实上有两点不同：  
** /me/profile仅支持user类型的token，相应的sys版的接口需要换成 /user/{userId}/profile  
** sys版本的scope需要前缀sys_，本例中应该申请 sys_profile   

```ruby
[1.1] GET "/me/profile" @returns Response<Profile>  
```
获取用户信息，包括用户所在企业的信息和用户偏好。  
    
```javascript
{
    "id":{guid},                   // 无意义的唯一id
    "name":{string},               // 实名
    "account":{string},            // 租户内的用户id，租户唯一
    "favoriteApps": [ {string} ],  // Favorite的应用code
    "favoriteTasks": [ {string} ], // Favorite的任务id
    "favoriteTags": [ {string} ],  // Favorite的标签
    "enterprise":
    {
        "id":{guid},
        "name":{string},
        "domain":{string},
        "style":{string},
        "logo":{uri}
    }
}
```

```ruby
[1.2] POST "/me/profile" @returns Response<Profile>  
```
尚未现实

```ruby
[1.3(5.9s)] GET "/me/positions" @returns Response<Position>  
```
尚未现实


## 2.x Task API  
## 3.x Task Execution API  
## 4.x Admin API  
* 文档尚待完善  

## 5.x Triple API  
* 文档尚待完善  

## 6.x System API  
* 文档尚待完善  

## 7.x Authorize API  
* 文档尚待完善  

## 8.x Stats API  
* 文档尚待完善  

## Push API (Long polling)
* 文档尚待完善

## Messenger API
* 文档尚待完善

# Platform APIs

除InfoPlus引擎提供的上述API外，作为InfoPlus的平台还需要周边的API符合一些规范。  

## Enterprise API
用于集成企业三元组信息，参见: <https://github.com/infoplus/docs/wiki/EnterpriseAPI>

## Notification API
两个作用： 
1. 发送Email通知，和SMTP服务器集成  
2. 集成其他渠道的通知
参见： <https://github.com/infoplus/docs/wiki/NotificationAPI>

## File API
* 非结构化存储  
* 文档尚待完善  

## Task Integration API
集成企业内其他系统的任务，统一呈现于任务中心
* 文档尚待完善  