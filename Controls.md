# 目录
1. [数据类型](#数据类型)
2. [控件类型](#控件类型)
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
    * [RepeatSection](#repeatsection)
    * [RepeatTable](#repeattable)

3. [控件属性](#属性)
4. [动态公式、样式、动作](#动态公式、样式、动作)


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
  
  类型              			| 名称      	|  用途描述  |
 ----------------------		| --------	| --        |
[Edit](#edit)          		| 文本框		| 单行文本   |
[RichText](#richtext)		| 大文本框   | 多行文本   |
[Remark](#remark) 			| 备注文本框 	| 可输入多行文本，但只显示一个图标表示有无输入 |
[Date](#date)				| 日期      	| 以yyyy-mm-dd的格式输入日期 |
[Check](#check) 			| 复选框    	| 复选项 |
[CheckList](#checklist)		| 复选框    	| 以代码表作为复选项 |
[Option](#option)      		| 单选框    	| 单选项 |
[OptionList](#optionlist)	| 单选框    	| 以代码表作为单选项|
[Select](#select) 			| 下拉框    	| 下拉输入 |
[Suggester](#suggester)		| 提示输入框 	| 带有智能提示的输入文本框 |
[Label](#label) 			| 标签      	| 标签显示内容，不可输入 |
[Hidden](#hidden) 			| 隐藏字段   | 隐藏内容，不显示 |
[Anchor](#anchor) 			| 链接      	| 超链接，可以多种方式打开 |
[File](#file)   			| 文件      	| 文件上传 |
[Image](#image) 			| 图片显示   | 显示图片 |
[Help](#help)  				| 帮助      	| 显示一个帮助图标，点上去出帮助提示 |
 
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



### 控件通用属性
所有控件所支持的通用属性如下


#### Edit

#### RichText

### Remark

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
#### RepeatSection
#### RepeatTable