InfoPlus有多处配置都会使用到变量，但格式有些不同。


| Format               | 表单引擎 | 表单公式 | [Beanshell](http://www.beanshell.org/) | 工作流引擎 | [Freemarker](http://freemarker.org/) | ExportAPI | 场景举例 |
|:---------------------|--------|--------|--------|--------|--------|--------|--------
| ${变量名}             | **Yes**| `?`   | *No* |**Yes**|**Yes**| **Yes** | 数据源／导出Word 
| ${变量名/前/后缀/默认值}| **Yes**| *No* | *No* | *No* | *No* | *No* | 实例名／Tag
| ${变量名.属性}         | *No*  | *No*  | *No* | *No* | **Yes**| *No* | Freemarker通知
| $变量名               | *No*  |**Yes**| *No* | *No* |*No* | *No* | 公式样式
| $变量名.属性           | *No*  |**Yes**| *No* | *No* |*No* | *No* | 公式样式
| ${"变量名"}           | *No*  | *No* |**Yes**|  *No* | *No* | *No* | 工作流脚本


* 表单数据参考：[FormData](FormData)