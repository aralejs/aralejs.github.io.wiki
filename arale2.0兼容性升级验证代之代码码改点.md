#### 注意
* 目前的改动完全是以兼容现有代码为前提, 所以有些地方可能看着不太规范. 本次改造的主要目的就是期望能把当前代码快速切换到arale2.0运行环境中, 并让用户可以通过2种方式来使用改造后的模块(原有的全局变量引用方式, 和标准模块引用方式).
* 模块后面的版本是对应的是改造的tag版本. 目前所有改造后的模块的版本都为2.0-SNAPSHOT.

### arale.base-1.1
* module函数增加context参数, 我们可以用来把接口暴漏到exports中, 而不是全局变量中
* 我们通过打包一个exports.js文件把arale中的接口暴露出去

### arale.class-1.0
* declare函数最后增加return. 给后续用来把返回的值赋值给exports

### arale.string-1.0, arale.array-1.1, arale.hash-1.0, arale.date-1.0, arale.number-1.0, arale.uri-1.0, arale.md5-1.0, arale.tmpl-1.0
* 这些都比较类似, 把构造函数直接赋值给module.exports

### arale.cookie-1.0 [demo](http://assets.dev.alipay.net/ar/demo/arale.cookie-2.0-SNAPSHOT.html)
1. 这个改动点, 有点多, 但是不复杂

### arale.event-1.1 [demo](http://assets.dev.alipay.net/ar/demo/arale.sloader-2.0-SNAPSHOT.html)
1. 把module函数传递的参数改为赋值到exports中, 然后自后在把exports的值暴漏到$E, E
2. 对arale.event等全局变量的依赖, 改为exports. (event.core.js)
3. domReady对arale.event.core进行了引用, 然后修改了很多. 不过这个方法准备删除, 后续arale.base中提供这个接口

### arale.dom-1.1 [demo](http://assets.dev.alipay.net/ar/demo/arale.sloader-2.0-SNAPSHOT.html)
1. sizzle.js 通过直接调用arale.dom暴漏出了两个接口filter_, sizzle我们直接把他赋值给exports中就行, 后续在统一的把exports暴漏到$Node中
2. sizzle.js中直接访问$Node, 而$Node
3. sizzle.js中声明了 $D, $Node, 作为局部变量, 然后在dom.js,和node.js执行完毕后, 会对这两个赋值
4. arale.dom中返回的exports中包含两个变量$D, $Node
5. 由于在dom中有一个为了方便dom对象绑定事件的方法, 所以引用到了arale.event, 但是在arale.event中也用到了arale.dom,所以包含了循环依赖, 而在我们的打包机制中是禁止这种循环依赖的, 所以目前利用$E先执行的时候会污染全局变量, 所以在dom执行的时候, 引用arale.event中的对象是没有问题的.
6. 把arale.dom中的node.js对event的依赖部分移动到event中, 作为event对arale.dom的增强. 那么只引入dom的话, 如果调用这个方法的话, 我们可以进行提示用户去加载arale.event模块.

### arale.fx-1.1 [demo](http://assets.dev.alipay.net/ar/demo/arale.fx-2.0-SNAPSHOT.html)
* 改动不复杂, 就是把相应的接口暴露到exports中

### arale.asepect-1.0 [demo](http://assets.dev.alipay.net/ar/demo/arale.aspect-2.0-SNAPSHOT.html)
* 改动不复杂, 其中在函数内部通过引用了全局变量来访问模块的接口, 改为内部引用

### arale.http -1.1[demo](http://assets.dev.alipay.net/ar/demo/arale.http-2.0-SNAPSHOT.html)
* $Ajax, $Jsonp暴漏到exports中, 对内部对$Ajax和$Jsonp的引用改为对exports上的接口引用
* 这个还需要更加仔细的测试

### alipay.http -1.1
* module.exports = alipay.http.core 直接把暴漏到全局的core接口直接赋值给exports即可.
* 对arale.http模块的全局引用改为require引用, 这个也需要在仔细测试

### alipay.localstorate-1.0 [demo](http://assets.dev.alipay.net/ar/demo/alipay.localstorage-2.0-SNAPSHOT.html)
* 改动点比较简单, 就是把相关接口抽取出来
## 组件升级改动点

### aralex.base-1.1
1. .js文件里面生命了本组件中要到的变量 
```
var arale = require('arale.base');
var declare = require('arale.class');
var $Aspect = require('arale.aspect');
var $A = require('arale.array');
var $Node = require('arale.dom').$Node;
var $E = require('arale.event');
```
2. , Widget, TplWidget都通过exports暴露出相应的接口
3. 一部分对全局变量的引用改为局部变量的引用(require)



### aralex.xbox-1.7  [测试地址](http://assets.dev.alipay.net/ar/demo/arale.sloader-2.0-SNAPSHOT.html)

* xbox.js 头部变为

```
var arale = require('arale.base');
require('arale.dom');
var $E = require('arale.event');
var $S = require('arale.string');
var $A = equire('arale.array');
var $H = require('arale.hash');
var declare = require('arale.class');
require('arale.fx');
var aralexBase = require('aralex.base');
exports.Xbox = declare("aralex.xbox.Xbox", [aralexBase.Widget],{
```

* domxbox.js 头部变为

```
exports.DomXbox = declare("aralex.xbox.DomXbox", [exports.Xbox], {
```
* stringxbox.js 头部变为

```
exports.StringXbox = declare("aralex.xbox.StringXbox", [exports.DomXbox], {
```
* iframexbox.js 头部变为

```
exports.IframeXbox = declare("aralex.xbox.IframeXbox", [exports.Xbox], {
```

### aralex.autocomplete-1.5  [测试地址](http://assets.dev.alipay.net/ar/demo/arale.sloader-2.0-SNAPSHOT.html)

1. controller.js 头部变为

```
var arale = require('arale.base');
var aralexBase = require('aralex.base');
var $E = require('arale.event');
require('arale.dom');
declare = require('arale.class');
//@$Loader.css;
module.exports = declare('aralex.autocomplete.AutoComplete', [aralexBase.TplWidget, aralexBase.], {
```

### aralex.validator.Validator-1.4 [测试地址](http://assets.dev.alipay.net/ar/demo/aralex.validator.Validator-2.0-SNAPSHOT.html)
1. ruleFactory.js 头部增加

``` 
var alipayHttpCore = require('alipay.http');    
var $E = require('arale.event');
```
2.  msgfactory.js 尾部增加
``` 
exports.MsgFactory = aralex.validator.MsgFactory;
```
3. validator.js 头部增加

``` 
var aralexBase = require('aralex.base');
module.exports = arale.declare(''aralex.);
```

### aralex.validator.ClassicValidator-1.4 [测试地址](http://assets.dev.alipay.net/ar/demo/aralex.validator.ClassicValidator-2.0-SNAPSHOT.html#)

1. classvalidator.js 头部增加

```
var $Node = require('arale.dom').$Node;
var $D = require('arale.dom').$D;
var $E = require('arale.event');
var $A = require('arale.array');
var Validator = require('aralex.validator.Validator');
module.exports = arale.declare("aralex.validator.ClassicValidator", [Validator], {
```

### aralex.calendar-1.4 [测试地址](http://assets.dev.alipay.net/ar/demo/aralex.calendar-2.0-SNAPSHOT.html#)

1. calendar.js 头部增加

```
var arale = require('arale.base');
var aralexBase = require('aralex.base');
var $Date = require('arale.date');
var $E = require('arale.event');
var $Node = require('arale.dom').$Node;
var $A = require('arale.array');
var $N = require('arale.number');
var declare = require('arale.class');
//@$Loader.css
module.exports = declare('aralex.calendar.Calendar',[aralexBase.TplWidget, aralexBase.],{
```
### aralex.switchable -1.1

1. switchable.js 头部增加

```
var arale = require('arale.base');
var declare = require('arale.class');
var $E = require('arale.event');
var $A = require('arale.array');
require('arale.dom');
var aralexBase = require('aralex.base');
module.exports = declare('aralex.Switchable', [aralexBase.Widget], {
```

### aralex.slider.ScrollSlider-1.5 [测试地址](http://assets.dev.alipay.net/ar/demo/aralex.slider.ScrollSlider-2.0-SNAPSHOT.html)

* scrollslider.js 头部增加

```
var arale = require('arale.base');
var $S = require('arale.string');
var $A = require('arale.array');
var declare = require('arale.class');
var Switchable = require('aralex.switchable');
var $Node = require('arale.dom').$Node;
var $Animator = require('arale.fx');
module.exports = declare('aralex.slider.ScrollSlider', [Switchable], {
```
