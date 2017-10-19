InfoPlus国际化综述，尚待完善。

目前有5种不同的技术支持InfoPlus的国际化。
支持Language Tag标准：https://tools.ietf.org/html/rfc5646
支持ISO 639标准：https://en.wikipedia.org/wiki/ISO_639

1.引擎后端国际化
效果：后台提示信息多语言支持
支持语言：en/zh
支持Locale：：en/en_*/zh/zh_*
实现方式：

2.引擎前端国际化
支持语言：en/zh

3.表单国际化

4.API国际化
效果：支持taskcenter等通过API获取的流程信息的多语言
支持语言：
实现方式：在API调用时，通过locale参数（方式1）或Accept-Language（方式2）传入语言串

5.messenger国际化
