# 目录
1. [数据类型](#数据类型)
2. [控件类型](#控件类型)

	2.1 [控件支持的数据类型](#控件支持的数据类型) 
	
	2.2 [控件通用属性](#控件通用属性)
	
	2.3 [控件列表](#控件列表)
	
    * [Edit](#edit)
    * [RichText](#richtext)
    * [Remark](#remark)
    * [Date](#date)
    * [Check](#check)
    * [CheckList](#checklist)
    * [Option](#option)
    * [OptionList](#optionlist)
    * [Select](#select)
    * [Suggester](#suggester)
    * [Label](#label)
    * [Hidden](#hidden)
    * [Anchor](#anchor)
    * [File](#file)
    * [Image](#image)
    * [Help](#help)
    * [Button](#button)
    * [LinkButton](#linkbutton)
    * [RepeatSection](#repeatsection)
    * [RepeatTable](#repeattable)

3. [控件属性](#属性)
4. [动态公式、样式、动作](#动态公式、样式、动作)
5. [验证](#验证)


## 数据类型
目前支持的数据类型： string anyURI XHTML integer double boolean date datetime User Organize Code File

  数据类型   | 说明 |
 --------- | ---  |
string     | 字符 |
anyURI     | URI链接地址 |
XHTML      | 大文本 |
integer    | 整型 |
double     | 浮点型 |
boolean    | 布尔型 |
date       | 日期，Unix时间戳,记录了1970年1月1日（00:00:00 GMT）以来的秒数 |
datetime   | 时间，Unix时间戳,记录了1970年1月1日（00:00:00 GMT）以来的秒数 |
User       | jaccount用户 |
Organize   | 组织机构 |
Code       | 代码表 |
File       | 文件(JSON格式) |

## 控件类型
目前支持的控件类型: 
  

| 类型 | 名称 | 用途描述 |
| --- | ---  | --- |
| [Edit](#edit)          		| 文本框		| 单行文本   |
| [RichText](#richtext)		| 大文本框   | 多行文本   |
| [Remark](#remark) 		| 备注文本框 	| 可输入多行文本，但只显示一个图标表示有无输入 |
| [Date](#date)			| 日期      	| 以yyyy-mm-dd的格式输入日期 |
| [Check](#check) 		| 复选框    	| 复选项 |
| [CheckList](#checklist)		| 复选框    	| 以代码表作为复选项 |
| [Option](#option)      		| 单选框    	| 单选项 |
| [OptionList](#optionlist)	| 单选框    	| 以代码表作为单选项|
| [Select](#select) 		| 下拉框    	| 下拉输入 |
| [Suggester](#suggester)		| 提示输入框 	| 带有智能提示的输入文本框 |
| [Label](#label) 		| 标签      	| 标签显示内容，不可输入 |
| [Hidden](#hidden) 		| 隐藏字段   | 隐藏内容，不显示 |
| [Anchor](#anchor) 		| 链接      	| 超链接，可以多种方式打开 |
| [File](#file)   		| 文件      	| 文件上传 |
| [Image](#image) 		| 图片显示   | 显示图片 |
| [Help](#help)  			| 帮助      	| 显示一个帮助图标，点上去出帮助提示 |
  
另有2个重复控件: RepeatSection（重复节） RepeatTable（重复表），这两个控件可以是其它控件的容器，重复节和重复表的内容都由多行组成，可以进行行的增、删、上下移功能

### 控件支持的数据类型
所有控件所支持的数据类型如下

 控件类型\数据类型 			| string | anyURI | XHTML | integer | double | boolean | date | datetime | User | Organize | Code | File |
 ------						| :--:   | :--:   | :--:  | :--:    | :--:   | :--:    | :--: | :--:     | :--: | :--:     | :--: | :--: |
 [Edit](#edit)  			| *      |        |       | *       | *      |         |      |          |      |          |      |      |
 [RichText](#richtext)		| *      |        | *     |         |        |         |      |          |      |          |      |      |
 [Remark](#remark)			| *      |        |       |         |        |         |      |          |      |          |      |      |
[Date](#date)				|        |        |       |         |        |         | *    |          |      |          |      |      |
[Check](#check) 			|        |        |       |         |        | *       |      |          |      |          |      |      |
[CheckList](#checklist)		| *      |        |       |         |        |         |      |          |      |          |      |      |
[Option](#option)      		| *      |        |       |         |        | *       |      |          |      |          |      |      |
[OptionList](#optionlist)	|        |        |       |         |        |         |      |          |      |          | *    |      |
[Select](#select) 			|        |        |       |         |        |         |      |          |      |          | *    |      |
[Suggester](#suggester)		|        |        |       |         |        |         |      |          | *    | *        | *    |      |
[Label](#label) 			| *      | *      | *     | *       | *      | *       | *    | *        | *    | *        | *    |      |
[Hidden](#hidden) 			| *      | *      |       | *       | *      | *       | *    |          | *    | *        | *    |      |
[Anchor](#anchor) 			| *      | *      |       |         |        |         |      |          |      |          | *    |      |
[File](#file)   			| *      |        |       |         |        |         |      |          |      |          |      | *    |
[Image](#image) 			| *      | *      |       |         |        |         |      |          |      |          |      | *    |
[Help](#help)  				| *      |        |       |         |        |         |      |          |      |          |      |      |
[Button](#button)			| *      |        |       |         |        |         |      |          |      |          |      |      |
[LinkButton](#linkbutton)	| *      |        |       |         |        |         |      |          |      |          |      |      |


### 控件通用属性
所有控件所支持的通用属性如下

 属性名称 			|  描述   		| 备注  |
 -----------		| ---------- 	| ---- |
 FieldName 			| 字段名称 		| 字段名称需要以field开头，驼峰格式 |
 GroupName			| 组名称   		| 重复节表的组名称需要以group开头，驼峰格式 |
 FieldType			| 数据类型 		| 必须选择控件支持的数据类型 |
 Description		| 字段描述 		| 用于在ide里查看所有字段描述,相当于文档,便于流程的维护 |
 CodeTable			| 对应的代码表	|  |
 PlaceHolder		| 文本框提示或确认提示	| [Edit](#edit) [RichText](#richtext) [Remark](#remark)显示文本输入提示，[Button](#button)[LinkButton](#linkbutton) [Check](#check)用于作为点击后弹出确认对话框中的文字|
 InitialValue		| 初值			| 字段的初值（不包括重复节表中的控件） |
 InitialR+			| 初值是否只读	| true|false |
 InitialCond		| 赋初值条件		| Blank 当字段为空值时候赋初值 Always 总是赋初值 |
 Parent				| 字段的联动父亲	| 选择另一个字段作为当前字段的父亲 |
 ValidateNotNull	| 验证非空		| true|false |
 ValidatePrompt		| 验证不通过出的提示 |  |
 ValidateRegEx		| 验证正则		|  |
  
#### PlaceHolder
　　PlaceHolder可提供控件预期输入内容的提示内容，在Edit,RichText,Remark都是这个用途，placeholder是一个html5的属性，在[浏览器支持列表(engine)](BrowserCompatibility)中ie8,ie9不支持，其余都支持。<br>
　　PlaceHolder还在[Button](#button)，[LinkButton](#linkbutton)，[Check](#check)这三个控件中有特殊的用途，可以作为button的click触发前或者checkbox的click触发前的提示信息，如果这三种控件在placeholder属性里填写了内容，那么点击时会弹出一个确认对话框，此时如果选择“是”，那么才认为点击有效，如果选择了否，那么就认为没有点击过。
　　
#### 初值
　　InitialValue,InitialR+,InitialCond三个属性用于设置字段初值。首先InitialValue只能设置非重复字段的初值，这个初值可以使用[内置变量](../FormData/#categories / 数据分类)。InitialR+属性确定了这个初值在前端是否可以修改，如果为true，那么前端这个字段是只读的。InitialCond有两种选择，Blank或Always，前者表示当该字段为空值时候就用InitialValue中的内容作为初值，如果不为空值，那么久不做替换；后者表示无论该字段原先值是什么内容，都用InitialValue中的内容替换作为初值。

#### 验证
　　ValidateNotNull,ValidatePrompt,ValidateRegEx三个属性用于设置字段的验证。ValidateNotNull设置成true，那么在提交时候前端会验证非空。另外前端可以用正则表达式的方式验证输入是否符合要求，正则表达式填在ValidateRegEx中，在验证不通过时候，前端会出填在ValidatePrompt里的提示信息。存盘时候不会验证非空，只验证正则，提交时候则两种都验证。<br>
　　int,double类型的edit以及日期控件都内置了正则表达式验证，也就是说这2个控件不必再填写ValidateRegEx和ValidatePrompt了。　
 
### 控件列表

#### Edit

#### RichText
 
 
 

#### Edit

#### RichText

#### Remark

#### Date
#### Check
#### CheckList
#### Option
#### OptionList
#### Select
#### Suggester
#### Label
#### Hidden
#### Anchor
#### File
#### Image
#### Help
#### Button
#### LinkButton
#### RepeatSection
#### RepeatTable


### 动态公式、样式、动作
　　表单字段的内容（值），外观（样式），是否可见，是否只读等等都可以根据同表单上其它字段值的变化而进行变化，这些我们称之为表单的动态设置，这些动态设置是跟着view而设置的，因为在不同的view上同一个字段可以有不同的公式、样式等，当然也可能在一个view上是动态设置的，另一个view上不是动态的。<br>
![动态设置](https://raw.githubusercontent.com/infoplus/docs/gh-pages/images/dynamic.jpg)　　

* ####动态公式
* ####动态样式
* ####动态动作

### 验证