## 使用场景

对于 Utility 类，如果有状态，并且需要实例化后才能使用时，推荐基于 Base 来实现。比如：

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

base 组件包含三个文件：

````
class.js  -- 提供 OOP
observable.js -- 事件
optionable.js  -- 选项
base.js
````

最常见的使用方式：

Switchable.js:

````
define(function(require, exports, module) {

    var Base = require('base');

    var Switchable = Base.extend({

        options: {
            zIndex: 9999,
            size: {
                 width: 300,
                 height: 400
            }
        },

        initialize: function(options) {
            this.setOptions(options);
        },

       show: function() {
           ...
       }
  });

 module.exports = Switchable;
});
````


Carousel.js:

````
define(function(require, exports, module) {

    var Switchable = require('./switchable');

    var Carousel = Switchable.extend({

        implements: ['XXable']

        options: {
            closeBtn: true,
            size: {
                 width: 800,
                 height: 600
            }
        },

        initialize: function(options) {
            this.superclass.initialize.apply(this, arguments);

            this.setOptions(options);
        },

       setContent: function() {
           ...
       }
  }, staticProperties);


   // Carousel.__meta  {  id, deps }

  // 还可以通过 implement 添加 instance 属性
  Carousel.implement({

      loadContent: function() {
      }

  });

  
 module.exports = Carousel;
});
````


使用实例：

````
define(function(require, exports, module) {

   var Carousel = require('carousel');

   var carousel = new Carousel(...);



});
````

XX.js:

````
define(function(require, exports, module) {

    var Base = require('base');

    var XX = Base.Class.create({

         inherits: YY,
         implements: Base.Observable,
      
         initialize: fn

    });

    XX.extend / implement

});

````





## 组件依赖

无


## 参考

1. http://yuilibrary.com/yui/docs/guides/
1. http://mootools.net/docs/core/Class/



## 开发计划

- 第一版：04.26 - 04.28
- 文档等：05.02 - 05.04
