# Abstract/概述
* 本文旨在描述流程平台PDF数字签章的工作原理和接入要求。
* 老版本参考：[SignatureAPI(已废弃)](SignatureAPI(Deprecated))。

#  模块关系

| 模块编号 | 名称 | 提供功能 |
|------|------|------|
|【A】| 流程平台 | 负责签章流程的配置、签署过程、提供签章相关API |
|【B】| 签章管理系统 | 负责提供签章分发授权管理、签署后文件的查看、和CA集成 |
|【C】| CA平台 | 负责提供API实现证书管理、签章管理、PDF签署能力 |
|【D】| SSO | 负责实现多因子认证（MFA）  |
|【E】| 导出API | 负责将Word导出为未盖章的PDF |

# SignatureAPI
* 签章API，需由 `签章管理系统` 实现。
* 签章API包括两部分：
  * 前端部分：提供用户选章页面
  * 后端部分，提供PDF签署能力。采用 `GraphQL` 协议。可注册到 [数据网关](https://github.com/infoplus/canvas-docs/wiki/Gateway) 
* 签章API[服务注册地址](https://github.com/ketanyun/docs/wiki/QService)为 `GraphQL` 内省地址（$ep）。

## 前端部分


## 后端部分 

```
type Query {
  # 服务发现，查询跳转地址 
  discovery() : SignatureConfiguration
  # 查询签章列表 
  seals(): [Seal!]
}
type Mutation {
  # 对PDF文件签名
  sign(file:URL!, seal:String!, x:Integer, y:Integer, keyword:String, comment:String) : Signature
}
```





#
#
#
#
#
#
#
#
#
#
#
#
#
#
#






# 后续内容待完善。

# Signature Type（签章类型）
```javascript
// TYPE: Signature
{
  // 继承自 File 类型的属性 
  id: {uuid},         // FileAPI的文件Id
  name: {string},     // 文件名
  size: {int},        // 文件大小
  uri: {uri},         // 文件访问地址 
  mime: {string},     // 文件类型，仅支持 "application/pdf"
  createTime: {long}, // 文件创建时间 

  // 签章所需信息 
  seals: [ { 
    x: {int},              // 盖章位置横坐标
    y: {int},              // 盖章位置纵坐标 
    placeHolder: {string}, // 盖章位置占位符 
    signer: {
      account: {string},   // 签署人账号  
      name: {string},      // 签署人姓名
    }, 
    permission: {
      sealTypes: [{string}],   // 允许使用的签章类型列表
      sealIds: [{string}],     // 允许使用的签章Id列表
      signers: [{string}],   // 允许签名的用户账号列表
    }
    template: {uri},        // 签章Word模版链接
    image: {uri},           // 印章图片
    description: {string},  // 印章描述 
    algorithm: {string},    // 印章的签名算法
    signature: {string},    // 印章的签名
    privateKey: {string},   // 印章的公钥
  } ]
}

```

# Signature Control（签章控件） 
* Signature 控件承载签章类型的数据结构，并且有以下状态：
## 未盖章状态 
* 判定条件为：uri 为空，或某个 seals[i].signature 为空 
* 此控件的界面将引导用户完成盖章过程  
* 如有 seals 有多个，则每个印章具有独立的已签/未签状态；用户需逐个触发点击盖章
## 已签章状态 
* 显示已盖的章的信息（seals[i].image & description) 
* 用户可删除盖章、验证盖章有效性（验证签名）  

# Signature API（签章接口）

```php
[S1] GET "/signature/{id}" @returns Response<Signature>
``` 
* 根据要签章的文件id，获取Signature数据结构  

```php
[S2] POST "/signature/{id}" @returns Response<Signature>
``` 
* 签章完成之后，回填签章信息给引擎，引擎再将签章信息推送到表单 


# Signature Logic（盖章逻辑）
* 未签章状态下，签章控件会提示用户点击对表单进行盖章
* 用户点击盖章后，调用引擎接口，引擎通过[ExportAPI](ExportAPI)根据表单数据和Word模版，生成PDF文件并存入[FileAPI](FileAPI)得到要盖章的文件信息存回控件
* 签章控件将用户导向到 SignatureService（签章服务，参考后续章节）的签名地址，并传递要盖章的文件id 
* 签章服务调用API S1，获取要签章的信息后，将这些信息传递给真正的第三方签章工具进行盖章 
* 签章服务在第三方签章服务盖章成功后，调用 API S2，回填盖章信息到InfoPlus引擎 
* InfoPlus引擎将信息推送给签章控件，签章控件完成盖章过程，状态变为“已盖章” 

其他说明：
* 流程开发这需设法通过代码或公式，填充Signature结构所需的permission和模版等信息 
* 如果 Signature整个结构为空，则默认为只需要盖一个章，盖章的Word模版为该步骤导出的Word模版 

