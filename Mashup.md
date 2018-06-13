# InfoPlus Form URIs

## 流程级  
* 【a1】指南页：/form/流程代码/start   

## 实例级
* 【e1】查看页：/form/e流水号/render  
* 【e2】管理页：/form/e流水号/admin    
* 【e3】打印页：/form/e流水号/print   
* 【e4】导出页：/form/e流水号/export/{format}  
* 【e5】匿名验真页：/form/e流水号/view/{token}  
* 【e6】转跳页：/form/实例GUID/render  

## 步骤级  
* 【s1】待办页（待办）：/form/步骤号/render  
* 【s2】回顾页（已办）：/form/步骤号/render  
* 【s3】打印页：/form/步骤号/print  
* 【s4】导出页：/form/步骤号/export/{format}  
* 【s5】匿名验真页：/form/步骤号/view/{token}  
* 【s6】抄送查看页：/form/步骤号/render?cc=true  


# InfoPlus Form Parameters


| Parameter | Type  | Default | Description   | 
|----------:|:------|:-------|:---------------|
| clear	  | boolean |  false | 仅显示表单，隐藏掉其他部分   
| entrust | boolean | false | 提示切换委托/模拟调试的用户
| theme	  | string  | - | 使用哪个主题，默认使用租户配置的   
| release | boolean | - | 仅【a1】，是否发起正式版 
| preview | boolean | false | 仅【a1】，是否强制显示预览页  
| task    | enum    | ? | 仅【e6】，可选值：none|all|done 
| cc      | boolean | false | 仅【s6】自动标记为已读   
