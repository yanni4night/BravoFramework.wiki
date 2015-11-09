`View` 层框架负责传递后端的模板数据给前端并渲染页面。因此它可以决定前端工程架构，[模块化支持](https://github.com/yanni4night/BravoFramework/wiki/PHP%E6%A8%A1%E5%9D%97%E5%8C%96)、[BigPipe](https://github.com/yanni4night/BravoFramework/wiki/BigPipe)和[静态资源收集](https://github.com/yanni4night/BravoFramework/wiki/PHP%E9%9D%99%E6%80%81%E8%B5%84%E6%BA%90%E5%8A%A0%E8%BD%BD)都只是它的一个方面。

除此之外，还应该包括什么呢？

* 用户设备感知：针对用户不同的网络环境、设备能力，提供不同的页面版本和资源优化方案。譬如，针对于弱网络的用户，关键js、css通过内联而不是外链输出