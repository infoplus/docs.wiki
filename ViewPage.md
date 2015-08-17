# 视图页(View Page)
* 所谓"视图页"是指的一个xsn文件里的多个视图（View）  
* 为了和[多视图/Multi View](MultiView)的机制区分，之后均称之为"视图页"(View Page)  
* 视图页的作用有：
1. 打印时作为分页符  
2. 非移动主题的渲染页中，当有1个以上的表单页时，会有多个标签引导用户快速定位  
3. 排序：渲染时多个页出现的顺序将按名称排序  



# 视图页命名  
* 同一个表单内的每个视图页必须拥有不同的命名  
* 我们借助此表单名增加规则来对多语言(Locale)和响应时(Width)进行支持，例如： 

```java
"Apply{360,zh-CN}"
```

这个名称的含义是：  
1. 该视图的显示名称是Apply  
2. 至少需要360px的屏幕  
3. 其语言是zh-CN  

* 命名举例：

| Name         | Title      | Width | Locale |
|:-------------|:-----------|:------|:-------|
| View         | View      | 默认    | 默认
| {360}        | 空串      | 360  | 默认
| View{360}    | View      | 360  | 默认
| View{zh-CN}     | View      | 默认   | zh-CN
| View{zh,360} | View      | 360 | zh
| View{360,en-US} | View      | 360 | en-US
| View{}       | View{}    | 默认   | 默认
| View{360}en   | View{360}en | 默认   | 默认

# 匹配规则
* 对于设置了本地化/响应时的视图，并非所有的视图页都会被展示
* InfoPlus会根据用户偏好的语言和屏幕尺寸来筛选所需的视图页
* InfoPlus优先按照语言筛选，在语言筛选的结果中，再筛选宽度

# 本地化逻辑(Localize)
* 用户的语言偏好来自两方面：
a）用户主动切换的语言（尚不支持）  
b）来自浏览器提供的Accept-Language头  
* 这种语言偏好的格式形如：

```java
"en-US;q=0.8,en;q=0.6,zh-CN;q=0.4,fr;q=0.2"
```
更多细节参见：
** RFC2616: Accept-Language <http://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html#sec14.4>
** RFC5646: Language Tags <https://tools.ietf.org/html/rfc5646>
** RFC4647: Language Tags匹配规则 <http://tools.ietf.org/html/rfc4647>

* 对于上面给出的偏好，我们的匹配规则举例：

| 视图页Locale集合         | 匹配的视图页Locale | 入选理由
|:-------------|:-----------|:-------|
| 默认        | 默认 |  
| 默认,en-US  | en-US | 
| 默认,en,en-US  | en-US |  首先按en-US, en-US不中才考虑后者
 | 默认,en,en-GB,zh-CN  | en | en-US无精确匹配，但en-US上级(en)匹配成功
| 默认,en-GB,zh-CN  | zh-CN | zh-CN之前的都无法命中
| 默认,en-GB,zh-TW  | 默认 | 所有偏好均无法命中，使用默认
| 默认,zh  | zh   | zh-CN上级命中
| 默认,jp  | 默认 | 所有偏好均无法命中，使用默认
| jp,zh-CN | zh-CN | zh-CN直接命中
| jp,zh-TW | jp | 所有偏好均无法命中其无默认，随机选择一个（一般是第一个）




# 响应时逻辑(Mobilize)
* 

