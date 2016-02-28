根据Word模版（docx格式），填充表单数据并导出为docx或pdf文件。

# Format:

```ruby
POST /docx?template={url}&data={json}&fields={json}
```

# Parameters:
* data: key-value(string-object) map，具体说明参见 [FormData](FormData) 的"数据表示"=>"传输数据"
* fields: key-value(string-field) map，key为该field的name，value是{field}对象，定义如下：
```javascript
{
    "name":{string},      // 字段的name，同fields的key
    "type":{string},      // 可选值请参见 [Controls](Controls)中定义的所有数据类型
    "groupName":{string}, // 格式形如："Resume//groupStudy"，表示一层重复节
}
```
* template: {uri}

# 返回值因Response的状态码而异:
* 200：返回导出后的文件下载（文件的二进制流）
* 400：Bad Request/参数错误，返回错误JSON格式为"Response"，参见[InfoPlusAPI](InfoPlusAPI)中的Data Types节
* 403：没有权限使用此API
* 500：服务端导出失败，返回JSON格式同上

# Word template design

* 可在Word文件中，插入如下格式的文本：
* ${fieldXXX} 或 ${XXX}
** ExportAPI会将此替换为表单数据(data)中的对应字段的值
* ${groupXXX}
** 必须是某个表格的某行的第一个单元格，表明此表格为重复表/节
** 重复的列区域：表格的所有列
** 重复的行区域：是此标签所在的行到此表格的最后一行  