# 智能助手API
* 包括三部分：
  * BotAPI：对外提供给前端界面集成使用的开放接口
  * KnowledgeAPI：后端对接企业的数据或其他接口的标准，需注册到[数据网关](https://github.com/infoplus/canvas-docs/wiki/Gateway)中 
  * BotTag: 聊天内容中含有的标签语法扩展

# BotAPI 
* 待完善 

# KnowledgeAPI 
* 

# BotTag：
## 外部链接 
```html
<a href="${url}" >链接</a> 
```
* 兼容html标签。无论是否指定target，均使用新窗口打开 

## 自动打开链接 
```html
<a href="${url}" data-operation="open(5)" >即将自动打开</a> 
```
* 5秒钟后内自动打开此链接。0或者负数无效

## 自动回复 
```html
<a href="#" data-operation="reply">操作</a> 
```
* 点击此链接后，将 a.innerText 作为文本直接回复给智能助手 


