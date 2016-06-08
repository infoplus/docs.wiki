## Application Settings（应用设置）
InfoPlus的应用有三种：
* 工作流应用：即一个表单工作流项目
* 企业应用：隶属于某个 [企业](EnterpriseSettings)的应用系统，或功能点，可显示在用户的可办页面中
* 全局应用：跨租户的应用，比如TaskCenter、Dashboard

### 工作流应用的可配置项
* Code：工作流代码，作为标识不应该被随意改动，只能在工作流编辑器修改	
* Name：显示名称
* Abbreviation：显示缩略名，名字过长时的用户友好配置
* IconPalette：图标相关，有待调整
* Secret：秘钥，用于Messenger和Engine之间的双向认证
* Description：描述
* Department：主管部门，可用于可办页的分类，会显示在表单渲染页上
* Contact：联系方式，会显示在表单渲染页上
* Tags：标签，逗号分割，其中第一个标签，作为该app的所属分类
* Scopes：调用API所需预授权的Scopes，参见[InfoPlusAPIs](http://developer.sjtu.edu.cn/wiki/InfoPlusAPIs)
* Singleton：每个用户对于此app只能发起一个活跃的实例。该实例结束后方可再发起
* Recommendation：推荐度，所有推荐度大于零的应用会被显示，并以此降序排序
* Visible：是否在TaskCenter中可见，False用于一些不可被用户发起的流程
* Rating：评价的星等，只读，后台定时重算。
* Rated：被评价次数，只读，后台定时重算。

### 企业应用的可配置项
* Name：同工作流应用。
* Secret：同工作流应用。
* AppUri：发起地址。
* Description：同工作流应用。
* Department：同工作流应用。
* Tags：同工作流应用。
* Scopes：同工作流应用。
* Recommendation：同工作流应用。
* Visible/VisibleBeta：用于上/下线一个企业应用，区分Beta版和正式版
* System：所属的业务系统，仅用于匹配相应的Task Integration API。