InfoPlus国际化综述，尚待完善。

目前有5种不同的技术支持InfoPlus的国际化。
* 国际化的语言定义，有过各种标准，[Overview](http://codel10n.com/what-is-correct-locale-tag-en_us-vs-en-us/)
  * IETF Language Tag(https://tools.ietf.org/html/rfc5646), based on [ISO 639](https://en.wikipedia.org/wiki/ISO_639)
  * [ISO 15897 POSIX Standard](https://en.wikipedia.org/wiki/ISO/IEC_15897)

1.引擎后端国际化
  * 效果：后台提示信息多语言支持
  * 支持语言：en/zh
  * 支持Locale：en / en_* / zh / zh_*
  * 实现方式：

2.引擎前端国际化
  * 支持语言：en/zh

3.表单国际化

4.API国际化
  * 效果：支持taskcenter等通过API获取的流程信息的多语言
  * 支持语言：
  * 实现方式：在API调用时，通过locale参数（方式1）或Accept-Language（方式2）传入语言串
    * 方式1：Request的locale参数，使用[ISO 15897 POSIX Standard](https://en.wikipedia.org/wiki/ISO/IEC_15897)，例如：en_US
    * 方式2：Http头的[Accept-Language](https://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html)，使用RFC规范[IETF Language Tag](https://tools.ietf.org/html/rfc5646)，例如：en-US
  
5.messenger国际化
