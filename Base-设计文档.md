## 使用场景

对于工具（Utility）类，如果有状态，并且需要实例化后才能使用时，推荐基于 Base 来实现。比如：

some-util.js:

````
define(function(require, exports, module) {
  var Base = require('base');

  var SomeUtil = Base.extend({
    initialize: function() {
      // ...
    },

    doSomething: function() {
      // ...
    }
  });

  module.exports = SomeUtil;
});
````

some-module.js：

````
define(function(require, exports, module) {
  var SomeUtil = require('someutil');

  var someutil = new SomeUtil();
  someutil.doSomething();

  // ...
});
````


## API 设计

Base 组件包含三个模块：

````
class.js    -- 提供 OOP 支持
events.js   -- 提供事件方法
options.js  -- 提供选项方法
base.js     -- Base 基类
````

提供的 API 如下：

````
// class.js 提供：
var A = Class.create({
  inherits: B, // 指明继承
  implements: [C, D] // 指明混入
  initialize: function() {  // 初始化方法
    this.superclass // 等价 B.prototype
  }
}, staticProperties);

A.extend(properties, staticProperties);
A.implement({ ... });

// events.js 提供：
var A = Class.create({
  implements: Events
});

A.on
A.off
A.trigger
A.once
A.offAll

// options.js 提供：
var A = Class.create({
  implements: Options
  options: { ... }
  initialize: function(options) {
    this.setOptions(options);
  }
});

// base.js 是将上面的功能都打包在一起：
var Base = Class.create({
  implements: [Events, Options]
});

````

### 最常见的使用方式

假设直接基于 Base 来开发 Switchable 组件（实际上应该基于 Widget 组件来开发）。

switchable.js:

````
define(function(require, exports, module) {
  var Base = require('base');

  var Switchable = Base.extend({
      options: {
        triggerType: 'mouse',
        delay: 1,  
        activeIndex: 0
      },

      initialize: function(options) {
        this.setOptions(options);
      },

      switchTo: function() {
        // ...
      }
  });

  module.exports = Switchable;
});
````

carousel.js:

````
define(function(require, exports, module) {
  var Switchable = require('./switchable');
  var Circular = require('./circular');

  var Carousel = Switchable.extend({
      implements: Circular,

      options: {
        circular: true
      },

      initialize: function(options) {
        this.superclass.initialize.apply(this, arguments);
        this.setOptions(options);
      },

      doSomething: function() {
        // ...
      }
  });
  
  module.exports = Carousel;
});
````

通过上面的方式，实现 Carousel 组件后，使用起来就很简单了：

````
define(function(require, exports, module) {
   var Carousel = require('carousel');

   var carousel = new Carousel(options);
   // ...
});
````

### 直接基于 Class 来创建类：

dog.js:

````
define(function(require, exports, module) {
  var Base = require('base');
  var Class = Base.Class;
  var Animal = require('./animal.js');
     
  var Dog = Class.create({
      inherits: Animal,
      implements: Base.Events,
         
      initialize: function() {
      },

      doSomething: function() {
      }
    });

  module.exports = Dog;
});

````



## 依赖

仅依赖 sea.js


## 参考

1. http://yuilibrary.com/yui/docs/guides/
1. http://mootools.net/docs/core/Class/


## 开发计划

- 第一版：04.26 - 04.28
- 文档等：05.02 - 05.04