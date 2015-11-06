由于涉及到至少4种语言，考虑：它们能以一种整体的方式组织模块吗？

参考 `npm package` 与 `bower package`，利用配置文件（\*.json）可以有效声明特性和依赖，也利于代码分析。但是，如果运行时不依赖该文件，则该文件难以做到正确维护，如果运行时读取该文件，无法保证效率。有一种方式是使用PHP开发一种机制在`编译`阶段将配置文件中的依赖注入PHP中，否则不能引用。但是这样又违背了之前的一个设计原则：*编译脚本不修改PHP逻辑*。

妥协可以这样做：

```php
class Child extends Base{
	
	// 这部分由编译脚本生成
	private $deps = array('module1', 'module2');
	
	function findModule($moduleName){
		return $this->$deps[$moduleName];
	}
}
```

即`编译`脚本不修改PHP逻辑，只注入数据。这样需要在书写的PHP类中预留一个空位用以正则识别，略丑。

### 模块化（PHP）
模块化方面，仍然以PHP作为主导，因此需要开发PHP模块化框架，同时也是运行时框架，同Tbview。

定义模块基类，所有自定义模块均需***显式***继承该类。

使用模板引擎分离PHP与HTML。

```php
/**
 * PHP 模块化类。
 * 
 * @class
 */
abstract class Component {

	private $smarty = new Smarty(); // 模板引擎
	private $initialData = null;
	
	public function __construct($data) {
		if(isset($data)){
			$this->initialData = $data;
		}
	}
	
	/**
	 * 获取模板文件。
	 */
	protected function getTplFile() {
		return 'tpl.tpl';
	}
	
	protected function getAbsTplFile(){
		return dirname(__FILE__) . '/' . $this->getTplFIle();
	}
	
	/**
	 * 渲染模板需要的数据。
	 */
	protected function getTplData() {
		return $this->initialData;
	}
	
	/**
	 * 核心输出接口。
	 */
	public function render() {
		return $smarty->render($this->getAbsTplFile(), 
				$this->getTplData());
	}
	
	/**
	 * 加载其它模块。
	 */
	public function load($componentName, $data) {
		$componentClass = $this->findComponent($component);
		$component = new $componentClass($data);
		return $component->render();
	}
	
	/**
	 * 查找指定的模块返回类名。
	 */
	private function findComponent($componentName) {
	// TODO
	}
}
```

并扩展模板引擎的指令，支持Component的调用：

```html
<div>
	{component name="componentName" data=data}
</div>
```

***模板***本身也可能有继承，但没有想到与PHP继承一致的解决方案。

```php
// Father/Father.php
class FatherComponent extends Component {
	
	protected function getTplFile() {
		return 'father.tpl';
	}
	
	protected function getTplData() {
		return array('name'=>'father');
	}
	
}
```

```html
<!--father.tpl-->
{block name="content"}
<div>Father</div>
{/block}
```

```php
// Son/Son.php
class SonComponent extends FatherComponent {
	
	protected function getTplFile() {
		return 'son.tpl';
	}
	
	protected function getTplData() {
		return array('name'=>'son'，'parentTpl'=>parent::getAbsTplFile());
	}
	
}
```

```html
<!--son.tpl-->
{extends file=parentTpl}
{block name="content"}
<div>Son</div>
{/block}
```
这种tpl路径引用得不是十分优雅，不过总比使用『../Father/father.tpl』要好。

JS也可能有继承，不过这取决于JS代码的继承实现方式，作为静态资源，JS的重点在于模块化规范。