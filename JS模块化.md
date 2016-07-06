JS模块化的要求是：

 1. 不依赖文件名的全局显式命名模块；
 2. 支持异步加载；
 3. 支持导出；
 4. 可以concat方式combo

按照要求，比较各类规范：

|规范|显式命名|异步加载|支持导出|Concatenation|
|----|----|----|----|----|
|CommonJS|✘|✘|✔|✘|
|AMD|✔|✔|✔|✔|
|CMD|✔|✔|✔|✔|
|ES6 Module|✔|✘|✔|✔|

后三种似乎不分伯仲，注意由于静态资源时间戳和模块命名的存在，命名三种规范的异步加载都不能直接使用，需要做转换。

未来考虑，我们采用ES6规范。

但目前ES6不被浏览器环境支持，解决方案是使用 babel 将 ES6 Module 转换为 [System import](https://github.com/ModuleLoader/es6-module-loader/blob/master/docs/system-register.md) 格式，从而支持concat。该过程由构建脚本支持。
