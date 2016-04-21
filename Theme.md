# Overview
* InfoPlus支持对渲染界面的深度定制化开发，即开发主题
* 每个[租户/企业](EnterpriseSettings)只能使用一种主题
* 主题可以简单的认为是一个包含了一些js/css/images的文件夹
* 主题根目录下必须至少有一个manifest.json的配置文件

# Theme vs. Screen vs. Skins
* 主题需支持多种屏(Multiscreen)，InfoPlus会按照场景不同而使用不同屏的js/css/images文件
* 主题和换肤的区别是：主题属于[租户配置](EnterpriseSettings)，换肤属于最终用户的行为，InfoPlus不提供显式的支持，可自行在主题内实现。

# manifest.json  

```javascript

{
    "name": {string},         // 主题名称
    "description": {string},  // 主题描述
    "authors": [ {string} ],   // 作者列表    
    "screens": [{
        // 屏的名字，可枚举，必填
        // 目前支持下面5种：desktop/mobile/android/ios/wechat
        // 其中并且后面3个会fallback到mobile，mobile会fallback到desktop
        "screen": {string},

        // 所需文件列表
        "sources": [{
            // 匹配路径，正则表达式，如不给出默认匹配所有
            // 如果匹配成功，依然会匹配下一组，即所有匹配中的文件都会被加载
            // 加载的顺序由匹配中的顺序严格保障
            "matches": [ {regexp} ],
            // 必填。css文件列表
            "css": [ {string} ],
            // 压缩后的css文件，如不给出使用"css"参数
            "css_min": [ {string} ],
            // 必填。js文件列表
            "js": [ {string} ],
            // 压缩后的js文件，如不给出使用"js"参数
            "js_min": [ {string} ]
        }]
    }] 
}

```

# Controls
* 主题支持的控件类型、及其对应的接口定义和数据格式，等待完善  

