## Toggle
### 用法及说明：
1. `<div class="toggle" id="toggle"></div>`
1. `new Toggle("#toggle");`
1. 两种界面风格，给div加上类名即可：`toggle-gray`，`toggle-white`
1. 如果希望默认处于选中状态，则应该添加类名`checked`

### 属性
参数名 | 只读 | 数据类型 | 说明
----- | ---- | ------- | ------
checked | 是 | boolean | 表明组件当前是否处于选中状态
### 构造函数
可以在一个DOM点上多次构造组件，但是第一次构造之后，其后的函数调用会忽略回调函数以外的其他参数

参数名 | 必需 | 数据类型 | 说明
----- | ---- | ------- | ------
selector | 是| string/node|可以是选择器字符串、DOM节点、jquery对象
setting | 否 | json    | {onchange:function(state){}}
### check
将组件切换到选中状态，返回组件本身

参数名 | 必需 | 数据类型 | 说明
----- | ---- | ------- | ------
### uncheck
将组件切换到未选中状态，返回组件本身

参数名 | 必需 | 数据类型 | 说明
----- | ---- | ------- | ------
### toggle
切换组件的选中状态，返回组件本身

参数名 | 必需 | 数据类型 | 说明
----- | ---- | ------- | ------
### val
判断组件当前是否处于选中状态，返回boolean值

参数名 | 必需 | 数据类型 | 说明
----- | ---- | ------- | ------
### bind
绑定回调函数，返回组件本身

参数名 | 必需 | 数据类型 | 说明
----- | ---- | ------- | ------
setting | 是 | json     | 构造函数中的回调函数部分，例如：{onchange:function(state){}}
## Tips
### 用法及说明：
1. `<div class="foo" id="foo"></div>`
1. `new Tips("#foo",{titleColor: "white",content: "target偏左,移動三角形指向水平正中(5)",position: "top",size:"default",});`

### 构造函数
参数名 | 必需 | 数据类型 | 说明
----- | ---- | ------- | ------
selector | 是| string/node|可以是选择器字符串、DOM节点、jquery对象
setting | 否 | json    | 

setting属性细节

参数名 | 必需 | 数据类型 | 说明
----- | ---- | ------- | ------
title  | 否  |  string |   
titleColor|否|  string | grb/#/color name
content| 是  |  string | 
titleBackgroundColor | 否 | string | grb/#/color name
contentColor | 否 | string | grb/#/color name
contentBackgroundColor | 否 | string | grb/#/color name
position| 否 | string | top bottom left right，默认bottom
size   | 否  | string | tiny small default large，默认default
pieriod| 否  | number | 毫秒
### Tips.removeAll
静态函数，用于关闭所有tips，无参数
## TabView
### 用法及说明：
```html
    <div class="foo">
        <div class="tab-tabs">
            <div class="tab-item">1</div>
            <div class="tab-item">2</div>
            <div class="tab-item">3</div>
        </div>
        <div class="body">
        <div class="tab-content">一</div>
        <div class="tab-content">二</div>
        <div class="tab-content">三</div>
        </div>
    </div>
```
```javascript
       new TabView(".foo", {
            defaultIndex: 1,
            trigger: "mouseenter",
            onchange: function(current, last) {
                console.log(current + "←——" + last);
            }
        });
```
### 属性
参数名 | 只读 | 数据类型 | 说明
----- | ---- | ------- | ------
### 构造函数
可以在一个DOM点上多次构造组件，但是第一次构造之后，其后的函数调用会忽略回调函数以外的其他参数

参数名 | 必需 | 数据类型 | 说明
----- | ---- | ------- | ------
selector | 是| string/node|可以是选择器字符串、DOM节点、jquery对象
setting | 否 | json    | {onchange:function(current,last){}}

setting属性细节

参数名 | 必需 | 数据类型 | 说明
----- | ---- | ------- | ------
title |  否  |  string |   
defaultIndex|否|string | 默认0
trigger| 否  | string  |mouseenter/click/none，默认click
onchange| 否 | string  |带两个参数，current、last
### switchTo
导航到某个选项卡，返回组件本身

参数名 | 必需 | 数据类型 | 说明
----- | ---- | ------- | ------
index | 是   | number  | 从0开始
### bind
绑定回调函数，返回组件本身

参数名 | 必需 | 数据类型 | 说明
----- | ---- | ------- | ------
setting| 是  | json    | 构造函数中的回调函数部分，例如：{onchange:function(current,last){}}
## Table
### 用法及说明
给普通table元素添加额外功能
### 构造函数
可以在一个DOM点上多次构造组件，但是第一次构造之后，其后的函数调用会忽略回调函数以外的其他参数

参数名 | 必需 | 数据类型 | 说明
----- | ---- | ------- | ------
selector | 是| string/node|可以是选择器字符串、DOM节点、jquery对象

### edit
使某个单元格处于编辑状态，返回组件本身

参数名 | 必需 | 数据类型 | 说明
----- | ---- | ------- | ------
selector| 是  |string/node|可以是选择器字符串、DOM节点、jquery对象，指向某个单元格

## Select
### 用法及说明
1. 模拟原生select控件
1. 
``` javascript
    <div class="select bar">
        <div class="select-holder"></div>
        <div class="select-menu">
            <div class="select-option" data-value="2">顺丰快递</div>
            <div class="select-option" data-value="3">圆通快递</div>
            <div class="select-option" data-value="4">韵达快递</div>
            <div class="select-option" data-value="5">丰通快递</div>
        </div>
    </div>
```
###