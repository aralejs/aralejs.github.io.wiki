arale 的 UI 组件使用模版机制，代码有一套默认的模版，如果使用者想要修改模版样式我们提供了以下方案

> 方案来源于讨论 [#135](https://github.com/alipay/arale/issues/135)

## 方案

采用更换前缀的方式来支持自定义样式，组件需要有一个约定的属性 `classPrefix` 来定义样式的前缀，此属性要由组件开发者添加。

组件

```javascript
var Overlay = Widget.extend({
  attrs: {
    classPrefix: 'ui-overlay'
  }
})
```

模版

```html
<div class="{{classPrefix}}  {{classPrefix}}-focused">
  <div class="{{classPrefix}}-header"></div>
  <div class="{{classPrefix}}-content"></div>
  <div class="{{classPrefix}}-footer"></div>
</div>
```

样式

```css
.ui-overlay {}
.ui-overlay-header {}
.ui-overlay-content {}
.ui-overlay-footer {}
.ui-overlay-focused .ui-overlay-content {}
```

组件开发者需要注意的是：**每次渲染模版的时候 model 上都要有 classPrefix，尤其是重复渲染的时候**。

如果要使用自定义样式，在实例化时只需要指定 `classPrefix: 'ui-overlay2'`，将样式的前缀也改成 ui-overlay2。

```javascript
new Overlay({
  classPrefix: 'ui-overlay2'
})
```

```css
.ui-overlay2 {}
.ui-overlay2-header {}
.ui-overlay2-content {}
.ui-overlay2-footer {}
.ui-overlay2-focused .ui-overlay-content {}
```

如果不使用模版，使用者可直接传 DOM元素，这样就不用设置 `classPrefix`。

```html
<div id="overlay" class="ui-overlay3  ui-overlay3-focused">
  <div class="ui-overlay3-header"></div>
  <div class="ui-overlay3-content"></div>
  <div class="ui-overlay3-footer"></div>
</div>
```

_ff_

```javascript
new Overlay({
  element: $('#overlay')
});
```

此方案跟样式的整体方案相关，支付宝的样式架构为一个样式池，所有的样式组件都对应一个唯一的 id，为了页面上不冲突允许代码适量冗余，所以 classPrefix 是对应这个 id 的。

- 好处：基于模板构建的组件，不同皮肤间可以做到彻底绝缘，彼此互不影响。
- 坏处：模板写起来比较麻烦，要注意传 `classPrefix`；无法复用任何已有皮肤的样式，必须全新写。

## 备选方案

相对方案一写法会简单些，



## 比较