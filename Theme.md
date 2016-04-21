# InfoPlus Theme Developer Mannual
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
    "screens": [{
        // 屏的名字，可枚举。目前支持下面5种：desktop/mobile/android/ios/wechat
        // 其中并且后面3个会fallback到mobile，mobile会fallback到desktop
        screen: {string},     
        js

    }] 
}

```


