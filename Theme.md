# Overview
* InfoPlus支持对渲染界面的深度定制化二次开发，即开发主题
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
            // 1. 如："js/render/Header.js"，表示相对于 /static/themes/{themeName}/ 的地址
            // 2. 如："/static/js/Example.js", 相对于infoplus引擎根目录的地址
            // 3. 如："https://cdnjs.cloudflare.com/ajax/libs/modernizr/2.8.3/modernizr.js"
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
* preview\Introduce<br>
　　描述：预览发起页面流程介绍<br>
　　构造参数:无<br>
　　接口：<br>
　　1. render() 渲染介绍页面，返回介绍页面的dom<br>
* preview\Start<br>
　　描述：预览发起页面发起流程按钮<br>
　　构造参数: onClick 传递点击时候回调函数<br>
　　接口：<br>
　　1. render() 渲染按钮，返回按钮的dom<br>
　　2. setVisible(visible)	设置是否可见<br>
　　3. isVisible() 返回是否可见<br>
　　4. hide() 隐藏<br>
　　5. show() 显示<br>
* preview\Layout<br>
　　描述：预览发起页面布局<br>
　　构造参数: 无<br>
　　接口：<br>
　　1. render() 渲染预览页面，返回页面dom<br> 
* render\Dialog<br>
　　描述：弹出式对话框<br>
　　构造参数: options<br>
```javascript
     options 
     {
           container:{$(dom)}                  //对话框的容器
           title:{string}                      //标题
           titleColor:{string}                 //标题颜色
           content:{string}                    //内容，可以是html
           footerFlex{boolean}                 //底部按钮是否是flex布局，如果不是的话靠右布局
           maxWidth:{number}                   //对话框最大宽度
           autoWidth:{boolean}                 //是否设置自动宽度
           onShow:{function}                   //对话框显示完毕后回调
           onClose:{function}                  //对话框关闭时候回调
           overflow:{string}                   //设置overflow
           lowZindex:{boolean}                 //是否用较低的zindex
           buttons: [                          //按钮对象，显示次序为从右向左
               {
                   name:{string},              //按钮名称
                   defaultButton:{boolean},    //是否高亮显示
                   callback:{function},        //回调
                   preventDefault:{boolean},   //回调是否可能阻止对话框的关闭
                   callOnClose:{boolean}       //是否在对话框隐藏时候调用该按钮的回调
               }
           ]
       ｝
```

　　接口：<br>
　　1.show() 显示对话框<br>
　　2.close() 关闭对话框<br> 
* render\Page<br>
　　描述：移动提交页<br>
　　构造参数: options<br>
```javascript
    options 格式
    ｛
           title:{string}                      //标题
           content:{string}                    //内容，可以是html
           onShow:{function}                   //对话框显示完毕后回调
           onClose:{function}                  //对话框关闭时候回调
           isDoAction{boolean}                 //是否是按了提交按钮而显示的page
           buttons: [                          //按钮对象，显示次序为从右向左
               {
                   name:{string},              //按钮名称
                   defaultButton:{boolean},    //是否高亮显示
                   callback:{function},        //回调
                   preventDefault:{boolean},   //回调是否可能阻止对话框的关闭
                   callOnClose:{boolean}       //是否在对话框隐藏时候调用该按钮的回调
               }
           ]
     ｝
 ```    
接口：<br>
　　1.show() 显示<br>
　　2.close() 关闭<br> 