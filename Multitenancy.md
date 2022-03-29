# 多租模式 
* 主要内容：
  * 单域名模式与多域名模式  
  * 流程平台与[科探云平台租户](https://github.com/ketanyun/docs/wiki/Multitenancy)关系 

# 多域名模式 

# 单域名模式 
* localhost 租户的配置 "CLOUD_HOST" 定义公有云域名 
* 当且仅当通过公有云域名访问时：
  * 用户token：按照当前登录用户的租户判定租户 
  * 应用token：通过URL附加"tenant"参数 
