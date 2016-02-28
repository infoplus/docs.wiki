===控件种类与数据类型===

'''目前支持的数据类型：''' string anyURI XHTML integer double boolean date User Organize Code File

{| style="background-color:#ffffcc;border-color:gray;" cellpadding="4" cellspacing="0" border="1"

|- style="color:white;background-color:#6199DF;"
! 数据类型
! 说明
|-
| string
| 字符
|-
| anyURI
| URI
|-
| XHTML
| 大文本
|-
| integer
| 整型
|-
| double
| 浮点型
|-
| boolean
| 布尔型
|-
| date 
| 日期，Unix时间戳,记录了1970年1月1日（00:00:00 GMT）以来的秒数
|-
| User 
| jaccount用户
|-
| Organize 
| 组织机构
|-
| Code
| 代码表
|-
| File
| 文件类型（JSON格式）
|}



'''目前支持的渲染类型:''' BoundEdit BoundRichText BoundDate BoundCheck BoundOption BoundSelect BoundRemark BoundAnchor BoundAction BoundLabel BoundHidden BoundSuggester BoundFile BoundImage BoundHelp

{| style="background-color:#ffffcc;border-color:gray;text-align: center;" cellpadding="4" cellspacing="0" border="1"

|- style="color:white;background-color:#6199DF;"
! dataType\renderType
! Edit
! RichText
! Date
! Check
! Option
! Select
! Remark
! Anchor
! Label
! Hidden
! Suggester
! File
! Image
! Help
|-
| string
| *  
| *  
| 
| 
| *
| 
| *
| *
| *
| *
| 
| *
| *
| *
|-
| anyURI
| 
| 
| 
| 
| 
| 
| 
| *
| *
| *
| 
| 
| 
| 
|-
| XHTML
| 
| *
| 
| 
| 
| 
| 
| 
| *
| 
| 
| 
| 
| 
|-
| integer
| *
| 
| 
| 
| 
| 
| 
| 
| *
| *
| 
| 
| 
| 
|-
| double
| *
| 
| 
| 
| 
| 
| 
| 
| *
| *
| 
| 
| 
| 
|-
| boolean
| 
| 
| 
| *
| 
| 
| 
| 
| *
| *
| 
| 
| 
| 
|-
| date
| 
| 
| *
| 
| 
| 
| 
| 
| *
| *
|
| 
| 
| 
|-
| User
| 
| 
| 
| 
| 
| 
| 
| 
| *
| *
| *
| 
| 
|  
|-
| Organize
| 
| 
| 
| 
| 
| 
| 
| 
| *
| *
| *
| 
| 
|  
|-
| Code
| 
| 
| 
| 
| 
| *
| 
| 
| *
| *
| *
| 
| 
|  
|-
| 推荐infopath控件
| 文本框
| 大文本框
| 日期
| Checkbox
| Option
| 下拉框
| 大文本框
| 文本框
| 文本框
| 文本框
| 文本框
| 文本框
| *待定
| 文本框
|-
| 支持fieldChange事件
| *
| 
| *
| *
| *
| *
| 
| 
| *
| *
| *
| 
| 
| 
|-
| 支持fieldRefer事件
| *
| *
| *
| *
| *
| *
| *
| 
| *
| *
| *
| 
| 
| *
|}


'''目前支持的Settings如下:'''

{| style="background-color:#ffffcc;border-color:gray;text-align: center;" cellpadding="4" cellspacing="0" border="1"

|- style="color:white;background-color:#6199DF;"
! 名称
! 所支持的renderType
! 说明
|-
| userTypes
| 
| 
|-
| fileSizeMax
| BoundFile
| 允许上传的最大文件大小(Byte)，直接写数字，如1024
|-
| fileTypes
| BoundFile
| 允许上传的文件后缀名，可以由多个以逗号分隔，例如txt,jpg
|}

===条件样式与条件公式===

'''条件样式:'''

'''规则'''为{style:CSS,condition:BOOL-EXPRESSION},其'''含义'''是当condition满足时候，该字段用CSS里的样式显示

CSS可以有多个,以;分割，设置一个style时候可以写成styleName:styleValue形式，如果要去掉一个以前动态设置的style可以写成styleName:null或者styleName:的形式，BOOL-EXPRESSION是一个布尔表达式，可以用内置函数，可以用表单字段，表单字段以$fieldName表示，布尔表达式不写代表总是true

例如：希望文本框(fieldEdit)大于等于80时候另一个标签控件(fieldLabel)显示绿色字体，小于60时候显示红色字体，其余时候显示控件原来的颜色，那么需要在fieldLabel上定义3条style(在render type编辑界面上):

{style:"color:red",condition:"$fieldEdit<60"}

{style:"color:null",condition:"$fieldEdit>=60 && $fieldEdit<80"}

{style:"color:green",condition:"$fieldEdit>=80"}


'''条件公式:'''

'''规则'''为{formula:EXPRESSION,condition:BOOL-EXPRESSION,type:TYPE},其中TYPE目前有"change"和"init"两种，init类型的公式只用于重复节和重复表中的字段新增初始化时候使用

TYPE=="change" 公式的'''含义'''是公式或者条件中任何涉及到的字段发生变化时，如果condition满足，该字段用EXPRESSION计算出来的值显示

TYPE=="init"   公式的'''含义'''是重复表或者节中新增一行或者一段时，如果condition满足，该字段用EXPRESSION计算出来的值作为初值

例1：希望选择课程(表单字段名为fieldCourse，类型为Code,CodeTable名为Course)的时候，带出教师(fieldTeacher)信息到表单上显示，需要在fieldTeacher上定义一条公式

{formula:"$fieldCourse.teacher",condition:"",type:"change"}

其中$fieldCourse.teacher代表当前所选fieldCourse课程的属性信息中的teacher字段，condition不写代表不用判断条件

例2：希望对重复表的某个数量字段(fieldCount)求和，把求和结果显示在重复表外面的合计字段(fieldSum),需要在fieldSum上定义一条公式

{formula:"sum($fieldCount)",condition:"",type:"change"}

其中sum是内置的求和函数

例3：希望重复表中的字段fieldCountry新增时候自动带出上一行的country值，需要在fieldCountry上定义一条公式

{formula:"$fieldCountry[$rowIndex-1]",condition:"",type:"init"}

其中$rowIndex代表了重复表中当前操作的行号，新增时候就是增出来的这行行号，$rowIndex是context里面一个特殊的变量，只在init公式里会出现


'''表达式解析'''
# 支持的数学运算符包括 + - * / %
# 支持的逻辑运算符包括 && || !
# 支持的比较运算符 > >= < <= == !=
# 支持的常量包括 字符串(以单引号括起来)，数字(由0-9.组成)，布尔值(true和false)
# 支持的求变量的属性，数组值以及变量中的函数值，其中数组下标可以用表达式计算，例如a={c:1,d:[1,2,3],e:function(){return true;}} 则$a.c==1 ， $a.d[$c]==2 ， $a.e()返回true
# 支持的内置函数包括如下(有待扩展)
## sum(value) 对value数组进行求和
## avg(value) 对value数组进行求平均
## count(value) 对value数组求数量
## toFixed(number,fix) 对number的第fix位进行四舍五入
## getBirthday(id) 根据身份证号取生日
## dateSpan(dateFrom, dateTo) 计算dateFrom和dateTo之间的天数
## concat(value, gapString, property) 拼接value，以gapString为间隔，如果value不是string而是一个对象，那么可以用property指定拼接对象的某个属性

'''其它注意点:'''
# 只有支持onFieldRefer的控件才能设置条件样式和条件公式
# 条件公式支持联动，例如fieldA的变动引起fieldB的变动，而fieldB的变动又引起fieldC的变动，则在表单上改变A时会同时引起B和C的变动
# 条件公式的联动可以有环路，例如设置A->B B->C C->A(箭头代表前者引起后者的变动),则改变B会引起C的变化，C的变化引起A的变化，但A的变化不会改变B，即不会循环变动
# 对于Code、User、Organize数据类型的字段(fieldA)
## 如果别的字段(fieldB)想根据该字段的值变化，则需要设置fieldB的公式为{formula:"$fieldA.value",condition:""}
## 如果fieldB想根据fieldA的显示的值变化，则需要设置fieldB的公式为{formula:"$fieldA.displayValue",condition:""}
## 如果fieldB也同样为Code、User、Organize并且想跟随fieldA变动，则设置fieldB公式为{formula:"$fieldA",condition:""}
## 如果fieldA具有属性attrC，fieldB想根据该属性变化，则设置fieldB公式为{formula:"$fieldA.attrC",condition:""}
## 如果fieldB也同样为Code、User、Organize且想根据fieldA的属性（例如teacher）变化，那么引起其变化的属性值必须有相应的_name字段支持，即必须fieldA同时具有属性teacher,teacher_name,设置fieldB公式{formula:"$fieldA.teacher",condition:""}，则fieldB的显示值和实际值都根据fieldA的teacher变化，如果fieldA只有teacher属性，但是没有teacher_name属性，那么在上例中fieldB只会改变其值，但是显示值会为空

===表单控件设置注意点===

# Remark 将大文本框长宽都设置为16
# Suggester 如果数据类型是Code,需要将代码表选择好
## 如果要让suggester控件支持onFieldChange事件，将字段的event设置为1024
## 如果要让suggester控件支持联动，可以设置字段的parent为另一个字段
# Anchor 在infopath里选择文本控件，在字段初值上设置连接地址；在settings里的displayText设置链接显示文字；在settings的windowMode设置显示模式，可选择六种模式（1 本窗口模式 2 本窗口非模式 3 新窗口对话框 4 新窗口模式 5 新窗口非模式 6 本窗口打开）；在settings的windowHeight设置窗口高度，在windowWidth设置窗口宽度。
# Hidden 可以调整其大小为0
# 如果要让控件支持onLocalFieldChange事件，要将字段的map填写好，格式是XXX=fieldxxx,YYY=fieldyyy（其中XXX是代码表项扩展信息的名字(也可以是self或者selfDisplayValue)，fieldxxx是字段名字，多个字段用逗号分隔）
# Select 只支持Embedded类型的代码表

===表单字段设置注意点===

===infopath表单域字段命名规范===
# 字段名称命名必须以字母开头，且可由字母和数字组成
# 所有域字段名称以field开头，驼峰格式
# 所有重复字段的组以group开头，驼峰格式

===infopath表单设计注意事项===
#repeatTable 表头必须有且只能有一行
#repeatTable 每行上的弹出菜单有时和重复表的右端稍离开一些，可以稍调整一下repeatTable的宽度
#repeatTable的新增按钮没有和重复表的左端对齐，可以将重复表放到一个表格中
#表格 行高的调整需要调表格padding，否则firefox,chrome行高度不会增高
#表格千万不要有太多行，可以拆成多个表格，分开画
#如果希望表格行是左或者右对齐的，请选择对齐方式，否则ie下都会居中，虽然infopath里看上去是左对齐的
#文字不要直接从word复制过来，可以先复制到notepad，再copy
#重复节的高度设为自动(清空高度)
#文件控件请设置宽度为固定像素值，百分比宽度不支持
#view的名字决定了view显示的次序，对于打印，每个view前自动分页
#如果需要在repeatSection中支持分页(即每个section前自动分页)，该repeatSection必须是view的顶级元素，即必须删除infoplus自动创建的最外层table，然后直接插入repeatSection
