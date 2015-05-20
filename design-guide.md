Welcome to the rosetta wiki!


# Rosetta1.0

## 一、  目标
* 1.  自定义标签
    ** i.   开发者使用简单
    ** ii.  过去需要关心模版、css、js
    ** iii. 现在以标签形式使用，资源管理自动完成
* 2.  简明的语法
    ** i.  自定义标签
    ** ii. 提供helper，而不是约定规则
* 3.  兼容性好、性能高、产品化、工程化
* 4.  自由整合三方库或者框架


## 二、  描述
* 1.  一切功能独立的模块都可以封装成element
* 2.  element集中维护模版、js、css，组成一个整体
* 3.  声明式开发，像写静态页面一样使用自定义element


## 三、  现状
* 1.  custom elements是web components标准中的一部分，但是由于兼容性问题无法落地产品（高端浏览器部分支持）
* 2.  polymer、x－tag等致力于处理web components的兼容性问题，但仍然只能满足高端浏览器，比如UC之类的手机端主流浏览器无法正常使用
* 3.  不论是标准还是业界知名公司的前端团队都在致力于简化前端开发方式，但目前都没有工程化、兼容性比较好的，尤其是涉及到国内各种android及其和各种手机端壳浏览器


## 四、  模块划分
    ** 1.  element编译模块（前端、node端编译共用）
    ** 2.  前端runtime：register新element类，create新element实例、渲染模版、执行事件逻辑、挂载可访问对象


## 五、  功能设计
* 1.  定义element
* 2.  element嵌套
* 3.  使用element标签
* 4.  动态使用element
* 5.  编译element的html、js、css
    ** i.  预编译element模版
    ** ii. css wrapper
    ** iii. js transformer
* 6.  element实例相互通信


## 六、  编译策略
* 1.  预处理：
    ** i.  css：wrapper一层element type为class
    ** ii. html：支持配置前端模版预处理器
* 2.  合并：
    ** i.  解析页面的element，以及element定义中依赖的element
    ** ii. 分页合并css、js
* 3.  插入策略：
    ** i.  找到layout，添加js block、css block
    ** ii. 插入页面extend layout的位置
    ** iii. 将合并后的css、js插入


## 七、  前端runtime策略
* 1.  渲染root dom
    ** i.  执行reigster注册新element
    ** ii.  解析、遍历custom element，render前执行register中的callback，得到element instance with el as the root dom
    ** iii.  以标签的ref属性为名字挂载到Rosetta，后续可以引用实现实例间相互通信
* 1. 渲染element内容、初始化
    ** i.  data传入tpl的js func得到模版字符串
    ** ii.  调用rsx编译模版字符串得到rsx的js func
        *** a)  如果有嵌套标签则递归之前的步骤
    ** iii.  匹配content的selector对应子模版，进行替换
    ** iiii.  传入root dom，执行各种初始化（callbackFunc中定义的事件、this引用的值）


## 八、css编译处理
### A、标准css scoping隔离element内外
    ** :host 内部找到外部
    ** ::shadow x-foo，指向shadow roots自己，便于找到外部找到内部
    ** ::content 在shadow里面控制子元素
    ** /deep/ 跨越shadow的隔离，css注入


### B、项目中常见的css的问题
    ** 全局变量
    ** 依赖
    ** 除去无用代码和冗余
    ** 压缩class名
    ** js和css变量值同步

    ** 异步加载css的闪动（css的不确定问题）
    ** 隔离
    ** css的样式覆盖机制


### C、rosetta需要解决的问题
    ** 内部包装，element的css只应用于内部
    ** 外部包装，外部css不影响element，有两种实现方式和一种替代选择
        *** 在css里重置作用域内所有选择器的所有可能的属性
        *** 在javascript里设置css

        *** 用户自行保证外部css对内部的影响
    ** 对外暴露覆盖接口
    ** 子元素的控制
        ::content


### D、实现
    ** css编译时自动添加element类型的class包裹
    ** 提供:host使开发者可以设置element根的样式，编译时将:host替换为element类型的class
    ** ::content用于选择子元素，运行时会在子元素模版根元素添加class为content，因此编译时css里的::content替换.content
    ** 因为目前可行的方案比较hack，故不实现外部包装，由开发者自行保证
    ** 提供js接口进行css覆盖


## 九、模版的编译处理
* RSX语法，生成html构造函数
* 剥离DOM树构造逻辑、事件绑定


## 十、js的编译处理
* register: function(name, afterRender) {}
* RSX编译html的构造树函数、事件绑定函数
* afterRender


## 十一、页面的编译处理
* 所有的custom elements包一层textarea
* 资源按照页面打包
    ** layout里挖坑
    ** layout或layout的继承里填页面资源的坑