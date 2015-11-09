# 理想前端架构

_本架构仅针对于PHP环境，但是其设计可扩展到其它语言_

`自然辩证法告诉我们，『理想』架构并不理想，它是一个权衡各种利弊的矛盾统一体。`

## 理想？
 - 组件化/模块化开发 
	 - 如何定义模块模块规范？
	 - 难点在于前端模块包含JS、CSS、HTML甚至PHP多种语言
 - 组件/模块解耦引用/依赖 
	 - 是否需要严格版本化，它将带来很复杂和冗余的实现，但是能避免单一故障蔓延的问题，但是能避免单一故障蔓延的问题
 - 静态资源智能打包 
	 - 需要的统计信息（访问量、修改频次）从哪获取？
	 - 效率如何保证？
	 - 考虑留接口，短期不予实现
 - 静态资源异步载入
	 - 如何处理时间戳？需要个对应关系
	 - JS对CSS有依赖，要连同CSS一同载入
 - 支持模块继承
	 - 如何处理PHP和JS双继承？
 - 支持分块构建
	 - 如何定义JS模块化规范？
 - 前端模板
	 - 模板片段如何实现与载体页面的解耦？
 - 性能
	 - 如何提升首屏指标


# Topic
1. [PHP模块化](https://github.com/yanni4night/BravoFramework/wiki/PHP%E6%A8%A1%E5%9D%97%E5%8C%96)
2. [BigPipe](https://github.com/yanni4night/BravoFramework/wiki/BigPipe)
3. [View层运行框架](https://github.com/yanni4night/BravoFramework/wiki/View-%E5%B1%82%E8%BF%90%E8%A1%8C%E6%A1%86%E6%9E%B6)
4. [JS模块化](https://github.com/yanni4night/BravoFramework/wiki/JS%E6%A8%A1%E5%9D%97%E5%8C%96)
5. [构建脚本](https://github.com/yanni4night/BravoFramework/wiki/%E6%9E%84%E5%BB%BA%E8%84%9A%E6%9C%AC)
6. [PHP静态资源加载](https://github.com/yanni4night/BravoFramework/wiki/PHP%E9%9D%99%E6%80%81%E8%B5%84%E6%BA%90%E5%8A%A0%E8%BD%BD)
7. [脚手架](https://github.com/yanni4night/BravoFramework/wiki/%E8%84%9A%E6%89%8B%E6%9E%B6)