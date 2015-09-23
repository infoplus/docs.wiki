# Overview
本文旨在解释表单数据、生命期、及其权限控制
（草稿，尚待完善）

# Introduction / 简介
* 表单数据的生命期按实例划分，不同实例之间没有耦合
* 数据分类
 * 字段数据：主表单画的字段
 * 内部变量：参加下表

| Var        | Explain | 
|:------------|:------------|
| _VAR_ACTION_ACCOUNT  | 当前办理用户的账号 |
| _VAR_ACTION_REALNAME | 当前办理用户名字   |
| _VAR_ACTION_ORGANIZE | 当前办理用户的部门，如该用户有多个部门，系统不保障顺序   |
| _VAR_ACTION_ORGANIZES | 当前办理用户的部门列表，可作为Datasource |
| _VAR_ACTION_INDEP_ORGANIZE  | 当前办理用户的独立部门，同上不保障顺序           |
| _VAR_ACTION_INDEP_ORGANIZES | 当前办理用户的独立部门列表，可作为Datasource |
| _VAR_ACTION_USERCODES | 当前办理用户的学工号列表 |
| _VAR_POSITIONS | 当前办理用户的院系岗位列表，符合[UserFilter](UserFilter)格式 |
| _VAR_OWNER_ACCOUNT | 实例所有者的账号 |
| _VAR_OWNER_REALNAME | 实例所有者的姓名 |
| _VAR_OWNER_ORGANIZES | 实例所有者部门列表 |
| _VAR_OWNER_USERCODES | 实例所有者学工号列表 |
| _VAR_PARTICIPANTS | 实例的参与人列表 |
| _VAR_STEP_CODE | 当前步骤代码 |
| _VAR_ADDR | 当前用户IP地址 |
| _VAR_NOW | 当前时间 |
| _VAR_NOW_YEAR | 当前时间:年 |
| _VAR_NOW_MONTH | 当前时间:月 |
| _VAR_NOW_DAY | 当前时间:日 |
| _VAR_RELEASE | 当前实例的是否时正式，ture或者false |


 * 自定义变量：
 * 附加属性：Code等类型的字段或一些变量会带有附加属性，通过加后缀表示
   * _Name后缀：作为Code时的显示值
   * _Codes和_Names：作为Datasource使用，每个条目之间回车分割
   * _Attr后缀：Code的额外属性

# Instance Stage / 实例阶段

# Life Cycle / 数据生命期
表单数据设计到如下
 1. 发起  
   # OnInstaneStarting  
 2. 办理
   # 读取
   3.表单渲染  
4.OnStepRendering  
* 修改的重复节字段请慎重，可能会带来FORM_DATA_UNAUTHORIZED异常:  
* 重复字段需有写权限，如不希望用户更改，请设置该group的控件属性readOnly=true  
* 当前[视图页/ViewPage](ViewPage)中如有未出现的字段 **（尚待核实）  

 3. 打印
 4. 完成

4.界面交互  
4.1 OnFieldChanging  
4.2 OnFieldSuggesting  
4.3 Formula  

5.OnActionClicking  
6.OnStepDoing/Saving  
7.持久化  

8.Completing  
9.Printing  


# Permission
