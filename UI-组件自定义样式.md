arale 的 UI 组件使用模版机制，代码有一套默认的模版，如果使用者想要修改模版样式我们提供了以下方案

> 方案来源于讨论 [#135](https://github.com/alipay/arale/issues/135)

## 方案

采用更换前缀的方式来支持自定义样式，组件需要有一个约定的属性 `classPrefix` 来定义样式的前缀。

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

原因：

- 

## 备选方案

## 比较