# Base 与 Widget 通用设计


## 实例成员

在 Arale 中，如果一个对象 object 是 Base 的实例，则该对象上含有以下几种类型成员（members）：

1. `this.options` - 实例初始化时的选项，比如 `classPrefix`、`shim` 等。`options` 选项只读不写，读取时用 `this.options.classPrefix` 来获取。

2. `this.attrs` - 与实例状态相关的属性，比如 `width`、`height`、`title` 等。`attrs` 属性可读可写，通过 `this.get('width')` 来获取属性值，通过 `this.set('width', 200)` 来设置属性值。设置属性值后，会自动触发 `change:attrName` 事件。对于设计良好的组件来说，属性在改变后，会实时反映到实例状态上。

3. `properties` - 直接添加在实例上的变量，比如 `this.element` 等。一个实例上拥有哪些 `properties`，由组件设计者决定。建议越少越好，如无必要，不要暴露给普通用户。

4. `methods` - 直接添加在实例上的方法，比如 `this.show()` 等。

对于 `properties` 和 `methods`，如果命名以下划线开头，表示是私有变量，仅供内部使用。


## 构造器参数

在 Arale 中，基于 Base 的类在实例化时，推荐遵循统一的参数命名和含义约定：

```js
var SomeClass = Base.extend({...});
var object = new SomeClass(config);
```

实例化时传入的参数叫 `config`，表示用户传入的配置信息。该配置信息里，可以有 attrs 属性的配置，也可以有 options 选项的配置，甚至可以有 properties 的配置。比如：

```js
var object = new SomeClass({
    classPrefix: 'super-box',  // options 配置
    width: 200, // attrs 配置
    element: '#test' // this.element 的配置
});
```

在 Base 的 `initialize` 方法中，已经对 options 和 attrs 配置做了处理，在 Widget 的 `initialize` 方法中，则进一步对 `this.element` 等 properties 做了处理。
