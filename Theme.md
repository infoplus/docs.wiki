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
            // 关于文件名的规则：支持3种格式：
            // 1. 如："js/render/Header.js"，表示相对于 /static/themes/{screen}/ 的地址
            // 2. 如："/static/js/Example.js", 相对于infoplus引擎根目录的地址
            // 3. 如："https://cdnjs.cloudflarecom/ajax/libs/modernizr/2.8.3/modernizr.js"，绝对路径
            "css": [ {string} ],
            // 压缩后的css文件，如不给出使用"css"参数
            "css_min": [ {string} ],
            // 必填。js文件列表
            // 注意有些内置的js请不要加载，这主要包括：
            //     jquery-1.7.1, jquery-ui-1.8.17
            "js": [ {string} ],
            // 压缩后的js文件，如不给出使用"js"参数
            "js_min": [ {string} ]
        }]
    }] 
}

```

# Controls
* 主题支持的控件类型、及其对应的接口定义和数据格式，等待完善  
