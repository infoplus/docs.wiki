# Overview
本文旨在解释表单数据、生命期、及其权限控制
（草稿，尚待完善）

# Introduction / 简介
字段数据、内部变量、其他变量

# Life Cycle / 数据生命期

1.实例发起  
2.OnInstaneStarting  
3.表单渲染  
4.OnStepRendering  
* 修改的重复节字段请慎重，可能会带来FORM_DATA_UNAUTHORIZED异常:  
* 重复字段需有写权限，如不希望用户更改，请设置该group的控件属性readOnly=true  
* 当前[视图页/ViewPage](ViewPage)中如有未出现的字段 **（尚待核实）  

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
