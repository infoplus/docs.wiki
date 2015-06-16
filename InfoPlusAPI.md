# Overview
InfoPlus official APIs for Workflow & InfoPlus Apps developers.

## Glossary
* App：应用，分三种，后面详述  
* Process：流程的一个实例（instance），有唯一的流水号  
* Task：一个具体的任务，可被一个或多个用户办理，一个task仅能被办理一次  
* Enterprise: 一个企业（或租户），参见 <https://en.wikipedia.org/wiki/Multitenancy>
* Triple: (User, Dept, Post) 企业架构三要素：用户、院系、岗位的三元组；Triple作为权限信息，标记用户在企业中的位置（Position:[Dept:Post]）  

## OAuth
* 如无特殊说明，InfoPlus的API均使用OAuth2协议保护  
* 调用API必须拥有一个合法的App身份（appId + secret） 

## Apps 
App分为三种类型：

| Type        | Enterprise  | Project | Explain | 
|:------------|:------------|:--------|:---|
| Global      | null        |  null   | 全局应用，不隶属于任何企业或工作流项目，如TaskCenter |
| Enterprise  | tenantId    |  null   | 企业应用，隶属于特定租户，用于和企业那个各种系统集成  |
| Workflow    | tenantId    |  code   | 工作流应用，即一个流程，典型应用如一个Messenger     |


## Tokens

# APIs

## Versions

### By evolution
当前版本是v2，但部分v1的api依然支持。如无特殊说明，本文档后面提及的api均为v2版  

### By mode
InfoPlus API同时提供两个语法上完全一致的版本：  
v2和v2d，区别是：v2针对的流程数据是正式数据；v2d针对的流程数据是beta数据  

## 1.x User API

## 2.x Task API