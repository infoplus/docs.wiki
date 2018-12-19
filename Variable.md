# 平台所有变量格式对比 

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

