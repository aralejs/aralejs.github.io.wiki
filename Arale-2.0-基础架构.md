Arale 2.0 的整体内容包括以下四部分：

1. **Infrastructure（基础架构）。**包括模块化开发框架 SeaJS, 以及 Base 和 Widget 基类。这是整个类库的基础，能从底层保证代码的书写规范、组件的构建方式、模块的调用方式等保持整体一致性。
1. **Utilities（工具组件）。**包括 jQuery, Zepto, Underscore, Storage 等等。工具组件的特点是，它们是锤子、斧头，其他组件只是使用它们，通过纯组合的方式来让整个类库变强大。工具组件里，绝大部分将直接来自社区已有的成熟组件。
1. **Widgets（UI 类组件）。**包括 Overlay, Dialog, Switchable, Tree 等等。目前 jQuery 社区和 CommonJS 等社区尚未有成熟方案，这些组件大部分将自主研发，将会是 Arale 类库的核心亮点之一。
1. **Developer Tools（开发者工具）。**这一块很重要，包括 spm, gjslint, docs-build 等工具。只有通过工具，与整个前端平台打通，才能实现前端的体系化。


## 基础架构图

![arale infrastructure](https://github.com/alipay/arale/blob/master/docs/assets/arale-infrastructure.png?raw=true)

