# Overview
* 为了增强非控件部分的表达能力，引入"ViewTags"概念，通过额外的语法来定义一些InfoPath无法支持的标签。

# Format
* 格式上，目前支持：
  1. MDX：[Markdown](https://en.wikipedia.org/wiki/Markdown)  Extension的部分格式，使用[Github的扩展](https://help.github.com/articles/basic-writing-and-formatting-syntax/)
  2. PUG的部分格式
* 启用方式，需在[ViewPage](ViewPage)上增加后缀[mdx]或[pug]
* 具体支持情况，请参考后面章节。

# MDX语法  
## 支持格式  

| 格式&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;| 效果        | 默认主题效果 | 附加css样式 |
|:-----------|:----------|:-------------|:----------|
| # 标题     | 普通标题     | 绿色竖线前缀  | mdx_heading |
| # \*\*标题\*\* | 重要标题     | 红色竖线前缀  | mdx_heading <br/>mdx_bold |
| # \_标题\_   | 警告标题     | 黄色竖线前缀  | mdx_heading <br/>mdx_italic |
| * 无序列表  | 无序列表  | 当有emoji前缀时，替代掉默认图标;<br/>emoji为 :none: 时，无修饰。 | mdx_ul_item | 
| 1. 有序列表 | 有序列表  | 同上       | mdx_ol_item |
| :emoji:   |  表情图标  | ✅ (:check:)    |  mdx_emoji_check <br/>mdx_emoji_none |

* 说明：对于有序/无序列表，可支持层级，每两个空格表示一层缩进。缩进会追加css样式： mdx_indent_i，i表示层级

## 绘制举例  

* 指南页绘制效果
![render page raw](https://raw.githubusercontent.com/infoplus/docs/gh-pages/images/preview-raw.png)
* 指南页处理后效果
![render page raw](https://raw.githubusercontent.com/infoplus/docs/gh-pages/images/preview.png)

* 渲染页绘制效果
![render page raw](https://raw.githubusercontent.com/infoplus/docs/gh-pages/images/render-raw.png)
* 渲染页处理后效果
![render page raw](https://raw.githubusercontent.com/infoplus/docs/gh-pages/images/render.png)


# PUG语法（草稿，待议）

* [spaces]i-{tag-name}[{attributes-list}]

# Tags
* i-header
* i-section
* i-li(ol)
* i-li(ul)
* i-icon(name)

