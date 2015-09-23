# Overview
* 本文旨在解释表单数据、生命期、及其权限控制
* 表单数据的生命期按实例划分，不同实例之间没有耦合

# Introduction / 简介
## 数据分类
 * 字段数据：主表单画的字段
 * 内部变量：参见下表

| Var        | Explain | 
|:------------|:------------|
| _VAR_ACTION_ACCOUNT  | 当前办理用户的账号 |
| _VAR_ACTION_REALNAME | 当前办理用户名字   |
| _VAR_ACTION_ORGANIZE | 当前办理用户的部门，如有多个不保障顺序   |
| _VAR_ACTION_ORGANIZES | 当前办理用户的部门列表，可作Datasource |
| _VAR_ACTION_INDEP_ORGANIZE  | 当前办理用户的独立部门，多个不保障顺序           |
| _VAR_ACTION_INDEP_ORGANIZES | 当前办理用户独立部门列表，可作Datasource |
| _VAR_ACTION_USERCODES | 当前办理用户的学工号列表 |
| _VAR_POSITIONS | 当前办理用户的身份，符合[UserFilter](UserFilter)格式 |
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

 * 自定义变量：通过Messenger或脚本定义的变量
 * 附加属性：Code等类型的字段或一些变量会带有附加属性，通过加后缀表示
  * _Name后缀：作为Code时的显示值
  * _Codes和_Names：作为Datasource使用，每个条目之间回车分割
  * _Attr后缀：Code的额外属性
## 数据查看
 * 除了直接查看表单展示外，还有如下两种方式辅助开发者调试：
  * 前端渲染数据[方式A]：在浏览器Console中，输入transformer.render.data查看加载数据
  * 前端渲染数据[方式B]：在浏览器Console中，输入transformer.render.save()查看当前数据
  * 前端传输数据[方式C]：通过浏览器网络通讯功能查看
  * 服务端传输数据[方式D]：通过查看Messenger调用入口处的JSON，转化之后的数据不一定准确
  * 持久化数据[方式E]：在IDE，Project的Instances中，点击实例后的放大镜
## 数据表示
 * 传输数据：如无特别声明所有传输采用key-value方式表示
  * 对于重复字段的数据，value是数组
  * 重复字段的定义可递归
  * 事件日期采用Unix时间戳
 * 持久化数据：使用InfoPath的Xml格式保存

# Instance Stage / 实例阶段
* 一个实例可能会经历一次或多次如下阶段：  
1. 发起  
2. 办理：待办中查看
3. 回顾：在办和已办中查看表单 
4. 打印  
5. 完成或终止  
6. 撤回
* 后面的解析会按上面阶段展开考虑

# Life Cycle / 数据生命期
## 发起
1. 数据初始内容为InfoPath中的数据模版，默认无数据
2. 发起时数据：
 2.1. 对于API发起的实例，可通过API参数以JSON给出，格式需符合上节的"数据表示"
 2.2. 对于发起页发起的实例，数据可由发起页获得
* **`CheckPoint 1`**: 对于存在发起页的，通过[方式C]查看
3. 发起中数据：
* **`CheckPoint 2`**: 通过[方式D]查看
* INSTANCE_STARTING事件中，可获得上述数据，并可修改
* **`CheckPoint 3`**: 通过[方式D]查看
* INSTANCE_STARTED事件中，可确认上述修改是否生效
4. 持久化：
* 数据直接转化成XML保存
* **`CheckPoint 4`**: 用户可在IDE中检查数据[方式E]

## 办理
### 渲染：数据从持久话到浏览器的过程
1. 持久化读入  
  * **`CheckPoint 1`**: 用户可在IDE中检查数据[方式E]
  * 引擎总会读入最新的持久化数据，而不一定是上个步骤提交的数据
2. 完善数据
  * 重新计算内部变量  
  * 计算非重复字段表单初值
  * 读入Code类型字段的附加属性
3. 触发STEP_RENDERING
  * **`CheckPoint 2`**: 用户可在Messenger端检查数据[方式D]
  * STEP_RENDERING可返回数据来影响界面呈现但不会持久化
  * 修改的重复节字段请慎重，可能会带来FORM_DATA_UNAUTHORIZED异常:  
  * 重复字段需有写权限，如不希望用户更改，请设置该group的控件属性readOnly=true  
4. 步骤字段权限处理
  * 引擎会按照步骤字段权限，过滤掉用户不可读的数据传输给前台
  * 当前[视图页/ViewPage](ViewPage)中如有画出的字段，会忽略该字段的步骤字段权限  
  * **`CheckPoint 3`**: 此时可在浏览器中检查[方式A和方式C均可]

### 交互：数据在浏览器中和用户交互的过程
1. 渲染初始化过程
  * 此过程不会公式等改变数据的事情
  * **`CheckPoint 4`**: 如此时界面和上一个CheckPoint不符，请检查控件类型
2. FIELD_CHANGING 事件
  * FIELD_CHANGING通过触发Messenger改变表单数据  
  * 按钮点击、公式级联等也会触发 FIELD_CHANGING 事件  
  * **`CheckPoint 5`**: 触发前后的数据可通过[方式C]检查  
  * **`CheckPoint 6`**: 可在Messenger端检查[方式D]  
3. FIELD_SUGGESTING 事件
  * FIELD_SUGGESTING通过触发Messenger改变表单数据
  * **`CheckPoint 7`**: 触发前后的数据可通过[方式C]检查，注意通讯的URL有所不同
  * **`CheckPoint 8`**: 对于外部代码表，可通过[方式D]
4. 公式和CodeTable级联
  * 公式和可由用户输入等其他任何可能的对数据的改变触发
  * 默认情况下CodeTable数据或Datasource改变时，会级联清空其下级CodeTable的显示数据
  * **`CheckPoint 9`**: 可通过[方式B]随时查看表单的当前数据

### 提交：数据在浏览器到持久化的过程

1. ACTION_CLICKING 动作按钮点击 
  * 存草稿和提交对于表单的生命期来说



## Review / 回顾
## Print / 打印
## Complete or Kill / 完成或终止
## Withdraw / 撤回