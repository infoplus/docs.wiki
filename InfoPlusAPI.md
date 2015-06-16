# Overview
InfoPlus official APIs for Workflow & InfoPlus Apps developers.

## Versions

### By history
当前版本是v2，但部分v1的api依然支持。如无特殊说明，本文档后面提及的api均为v2版  

### By mode
InfoPlus API同时提供两个语法上完全一致的版本：  
v2和v2d，区别是：v2针对的流程数据是正式数据；v2d针对的流程数据是beta数据  

## Glossary
* app：应用，分三种，后面详述
* process：流程的一个实例（instance），有唯一的流水号
* task：一个具体的任务，可被一个或多个用户办理，一个task仅能被办理一次
* triple: (user, dept, post) 用户、院系、岗位三元组，作为权限信息，用来真实标记用户在企业中的位置（position）

## Tokens

# APIs

## 1.x User API

## 2.x Task API