# 变量格式对比 

* InfoPlus有多处配置都会使用到变量，但格式有些不同。
* 表单数据参考：[FormData](FormData)
* 表单公式的使用：[控件动态设置](Controls#%E5%8A%A8%E6%80%81%E8%AE%BE%E7%BD%AE)

| Format               | 表单引擎 | 表单公式 | [Beanshell](http://www.beanshell.org/) | 工作流引擎 | [Freemarker](http://freemarker.org/) | ExportAPI | 场景举例 |
|:---------------------|--------|--------|--------|--------|--------|--------|--------
| ${变量名}             | **Yes**| `?`   | *No* |**Yes**|**Yes**| **Yes** | 数据源／导出Word 
| ${变量名/前/后缀/默认值}| **Yes**| *No* | *No* | *No* | *No* | *No* | 实例名／Tag
| ${变量名.属性}         | *No*  | *No*  | *No* | *No* | **Yes**| *No* | Freemarker通知
| $变量名               | *No*  |**Yes**| *No* | *No* |*No* | *No* | 公式样式
| $变量名.属性           | *No*  |**Yes**| *No* | *No* |*No* | *No* | 公式样式
| ${"变量名"}           | *No*  | *No* |**Yes**|  *No* | *No* | *No* | 工作流脚本

# Beanshell类型的格式示例 

```java
// 读取表单日期控件转换格式，实例名称使用 
// 实例名称配置：${fieldFZ}${fieldXingMing}到${fieldChuFangGuoJia}因公出国（境）
long t=${"fieldChuGuoKaiShiRiQi"};
if( t > 0 ) {
    String rq=new java.text.SimpleDateFormat("yyyy年MM月dd日").format(new java.util.Date(t * 1000));
    $.put("fieldFZ",rq);
}
```

```java
// 报错1
error.report("WTF"); 
```

```java
// 报错2
String rest=${"fieldName"};  // 获取表单值
String info="信息不能为空";
if(rest.equals("")){
    error.report(info); 
}
```

```java
// for循环重复节 
List results = ${"fieldSZYXYJ"};
for(String result : results) {
  if (result.equals("1")) {
    return "approve";
  }     
}
return "reject";
```

```java 
// 协议判断 是否已审核
return "1".equals($${"fieldMyDepartmentApprove"}) ? "yes" : "no"; 
```
```java
// 判断是否全部通过
int passedCount = 0;
Collection results = ${"fieldMyDepartmentApprove"};
for (Object r : results) {
    if ("1".equals(r)) passedCount++;
}
int size = results.size();
if (passedCount == size) return "all";
return "some";
```


# 表单变量列表
```java
_VAR_ACTION_ACCOUNT: 执行人jaccount
_VAR_ACTION_INDEP_ORGANIZE: 执行人独立部门
_VAR_ACTION_INDEP_ORGANIZE_Name: 执行人独立部门名称
_VAR_ACTION_INDEP_ORGANIZES_Codes: 执行人独立部门代码列表(多个部门代码用回车分隔)
_VAR_ACTION_INDEP_ORGANIZES_Names: 执行人独立部门名称列表(多个部门名称用回车分隔)
_VAR_ACTION_ORGANIZE: 执行人部门
_VAR_ACTION_ORGANIZE_Name: 执行人部门名称
_VAR_ACTION_ORGANIZES_Codes: 执行人部门代码列表(多个部门代码用回车分隔)
_VAR_ACTION_ORGANIZES_Names: 执行人部门代码名称列表(多个部门名称用回车分隔)
_VAR_ACTION_PHONE: 执行人电话
_VAR_ACTION_REALNAME: 执行人姓名
_VAR_ACTION_TITLE: 执行人称谓
_VAR_ACTION_USERCODES: 执行人学工号(多个学工号用回车分隔)
_VAR_ADDR: ip地址
_VAR_ENTRY_NUMBER: 流水号
_VAR_EXECUTE_INDEP_ORGANIZE: 执行人有权执行该步骤的独立部门代码
_VAR_EXECUTE_INDEP_ORGANIZE_Name: 执行人有权执行该步骤的独立部门名称
_VAR_EXECUTE_INDEP_ORGANIZES_Codes: 执行人有权执行该步骤的独立部门代码列表(多个部门代码用回车分隔)
_VAR_EXECUTE_INDEP_ORGANIZES_Names: 执行人有权执行该步骤的独立部门名称列表(多个部门名称用回车分隔)
_VAR_EXECUTE_ORGANIZE: 执行人有权执行该步骤的部门代码
_VAR_EXECUTE_ORGANIZE_Name: 执行人有权执行该步骤的部门名称
_VAR_EXECUTE_ORGANIZES_Codes: 执行人有权执行该步骤的部门代码列表(多个部门代码用回车分隔)
_VAR_EXECUTE_ORGANIZES_Names: 执行人有权执行该步骤的代码名称列表(多个部门名称用回车分隔)
_VAR_EXECUTE_POSITIONS: 执行人有权执行该步骤的岗位三元组信息，格式：（部门:岗位:学工号 多个回车分隔）
_VAR_NOW: 当前时间unix时间戳（1970年以来的秒数）
_VAR_NOW_DAY:   当前日
_VAR_NOW_MONTH: 当前月
_VAR_NOW_YEAR:  当前年
_VAR_OWNER_ACCOUNT: 流程发起者jaccount
_VAR_OWNER_ORGANIZES_Codes: 流程发起者部门代码列表(多个部门代码用回车分隔)
_VAR_OWNER_ORGANIZES_Names: 流程发起者部门名称列表(多个部门名称用回车分隔)
_VAR_OWNER_PHONE: 流程发起者电话
_VAR_OWNER_REALNAME: 流程发起者姓名
_VAR_OWNER_TITLE: 流程发起者称谓
_VAR_OWNER_USERCODES: 流程发起者学工号(多个学工号回车分隔)
_VAR_POSITIONS: 执行人岗位三元组信息 格式：（部门:岗位:学工号 多个回车分隔）
_VAR_RELEASE: 是否正式发起
_VAR_STEP_CODE: 步骤名称
_VAR_STEP_NUMBER: 步骤号
_VAR_URL: 发起url
_VAR_URL_Attr: 发起参数(json格式),例如："{"release":"false","entrust":"true"}"
```
