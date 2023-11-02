# Component lifecycle

This is what happens when we render (echo) a component
```mermaid
graph TD;
    A[Added] --> B[Mount] --> C(Render sub components) --> D[Mounted] --> E(Render current component);
```

We can add hooks that are called during different moments at component rendering process:
1. **Added** event: when a component is added into another 
2. **Mount** event: before the rendering of sub components 
3. **Mounted** event: after the rendering of sub components

The Component class has 3 methods for registering callbacks for these events:
* `added(callable $callback)`
* `mount(callable $callback)`
* `mounted(callable $callback)`

Example:
```php
<?php
use Sy\Component;

$a = new Component();
$a->mounted(function () {
    echo 'A Mounted' . PHP_EOL;
});
$a->mount(function () {
    echo 'A Mount' . PHP_EOL;
});
$a->added(function () {
    echo 'A Added' . PHP_EOL;
});

$b = new Component();
$b->mounted(function () {
    echo 'B Mounted' . PHP_EOL;
});
$b->mount(function () {
    echo 'B Mount' . PHP_EOL;
});
$b->added(function () {
    echo 'B Added' . PHP_EOL;
});

$a->setVar('SLOT', $b); // B is added into A
echo $a; // Render A
```

Will result:
```
B Added
A Added
A Mount
B Mount
B Mounted
A Mounted
```

## When do I need to use these hooks?

As a best practice, we recommend to make initilization stuff during the mount stage:

```php
<?php

use Sy\Component;

class MyComponent extends Component {

	public function __construct() {
		$this->mount(fn() => $this->init());
	}

	private function init() {
		$this->addTranslator(__DIR__ . '/lang');
		$this->setTemplateFile(__DIR__ . '/mycomponent.tpl');
		$this->setVars([
			'HELLO' => $this->_('hello'),
			'B' => new B()
		]);
	}

}
```

