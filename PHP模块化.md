首先讨论前端模块化，一个模块包括：

+ module.php
+ module.css
+ module.js
+ img
  + module.png
  + module.mp3


这里涉及到至少4种语言：PHP、HTML、CSS、JS，多种二进制资源：图片、Flash、视频、音频等，难点即是如此。

##### 问：它们能以一种整体的方式组织模块吗？
##### 答：组织可以，调用则很难，因为PHP是运行在Server端，其余在Front端。后端的调用关系与前端不一定对应。那为什么把这四种代码组织在一起呢，而不是分别放在不同的目录层次下？其实也是可以的，但是放在一起的资源一般相关性比较大，易于人类维护。

##### 问：模块间的依赖如何声明？

##### 答：显式声明依赖的好处是，可以很容易分析各个模块之间的调用。参考 `npm package` 与 `bower package`，利用配置文件（\*.json）可以有效声明特性和依赖，也利于代码分析。但是，如果运行时不依赖该文件，则该文件难以做到正确维护，如果运行时读取该文件，无法保证效率。有一种方式是将依赖配置文件转换成PHP，即可在运行时放心读取。
##### 有一个问题是，JS的依赖是否和PHP的依赖一致呢？答案是可以不一致，那是不是要写两份依赖配置文件呢。其实大可不必搞那么复杂，只要是依赖，不管PHP还是JS，那么都当做是模块的依赖即可。

下面讨论PHP模块化。

PHP模块定义为某一基类的子类，所有自定义模块均需要***显式***继承该类。这样能让我们以类的方式编码，同时让编程环境更透明。

```php

class MyComponent extends BaseComponent {

}

```

鉴于PHP代码中与HTML混写的失控，考虑采用老方案：`模板引擎`。

默认，模块渲染同名的tpl文件。
```php

abstract class BaseComponent {

    public function display() {
        return $engine->render($this->template, $this->data);
    }

}

```

覆写 _display_ 方法来返回其它内容，比如，加载另一个PHP文件。

考虑采用 [Twig](http://twig.sensiolabs.org/) 引擎，该语法跨语言，有许多 Python、Java 和 JS 的实现。

模块之间是可以继承的，比如：

```php

Component::requireComponent('MyComponent');

class SubComponent extends MyComponent {

}

```

被继承的模块需要显式声明引入。

模块之间的调用，统一使用唯一一个API：`load`，在模板中同样可以使用。

可以认为模块只有一种，这让入门更容易。实现起来，模块可以有几种子类：
 - Component：普通模块
 - Action：页面入口
 - Pagelet：BigPipe 概念