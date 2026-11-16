# Component lifecycle

A component is a stringable object: rendering it (`echo $component` or `$component->render()`) builds a tree of components and turns it into a string.

Two distinct moments must be separated:

1. **Attach**: the component is added into a parent with `setVar()` or `setBlock()`.
2. **Render**: the component tree is turned into a string.

```mermaid
graph TD;
    N["new MyComponent()"] --> S["setVar() / setBlock()<br/>attach to a parent"];
    S --> AD["Added"];
    AD --> R["echo / render()"];
    R --> AD2["Added<br/>(root component only, if not fired yet)"];
    AD2 --> M["Mount"];
    M --> C["Render sub components (depth-first)"];
    C --> MD["Mounted"];
    MD --> T["Render own template"];
    T --> CACHE["Result cached on the instance"];
```

The `Added` event belongs to the **attach** phase. It is fired during `render()` only for a component that was never attached to a parent (the root component).

> **Note about `setComponent()`.** It was introduced when `setVar()` only accepted strings, and it is now a strict alias of `setVar()`: `setComponent($where, $component, $append)` simply calls `setVar($where, $component, $append)`. It is kept for backward compatibility and behaves exactly the same way, including the translator transmission and the `Added` event. Prefer `setVar()` in new code, which handles both strings and components.

## The constructor

`Sy\Component::__construct()` is intentionally empty. Subclasses do not need to call
`parent::__construct()`; the call is still accepted only for backward compatibility with
legacy code. Template creation is lazy, so this has no functional cost.

The constructor is the right place for **static wiring**:

* `setTemplateFile()` / `setTemplateContent()`;
* `addTranslator()`;
* `addCssLink()` / `addJsLink()` (web components);
* hook registration: `added()`, `mount()`, `mounted()`.

Content, translations and child components belong to the **mount** stage (see
[When do I need to use these hooks?](#when-do-i-need-to-use-these-hooks)):

```php
<?php

use Sy\Component;

class MyComponent extends Component {

	public function __construct() {
		$this->setTemplateFile(__DIR__ . '/mycomponent.tpl');
		$this->addTranslator(__DIR__ . '/lang');

		$this->mount(function () {
			$this->init();
		});
	}

	private function init() {
		$this->setVars([
			'HELLO' => $this->_('hello'),
			'CHILD' => new MyChildComponent(),
		]);
	}

}
```

> **Hierarchy caveat.** Relying on the empty base constructor is safe only as long as no
> intermediate class defines a real constructor. If your own hierarchy adds one,
> subclasses that omit `parent::__construct()` will silently skip it: add the call back
> at that point.

## The three events

| Event | Fired when | Register with | Typical use |
| --- | --- | --- | --- |
| **Added** | The component is attached to a parent (or, for the root, at the beginning of its first render) | `added(callable $callback)` | React to the insertion: read the parent, initialize data that depends on the parent context (form initialization and submit handling use this) |
| **Mount** | At the beginning of the first render, before sub components are rendered | `mount(callable $callback)` | Fill slots and blocks (`setVar`, `setVars`, `setBlock`), call `_()` translations, create sub components |
| **Mounted** | After all sub components have been rendered | `mounted(callable $callback)` | Post-process children: collect CSS/JS, aggregate data, inject a debug bar, finalize a page |

Callbacks receive **no arguments**. When the closure is declared inside a class method, `$this` is the component instance (this is the recommended way). Inside an `added` callback, `getParent()` already returns the parent, and the parent translators have already been copied onto the component.

## Ordering rules

* Callbacks of the same event run in registration order (FIFO).
* The traversal is a pre-order depth-first walk: `mount` goes **top-down**, `mounted` goes **bottom-up**.

For two components `A` (parent) and `B` (child):

```
A Added          <- during A->setVar('SLOT', $b), before A is rendered
A Mount
  B Added        <- already fired at attach time
  B Mount
  B Mounted
A Mounted
A render itself
```

* Components held by `$vars` are rendered first, in insertion order, then components held by blocks.
* **Every** component stored in a var or a block is rendered, even if the template does not use the corresponding slot. Its hooks run and its output is simply discarded.

## Rendering is memoized

The rendered string is cached on the instance at the end of the first render:

* Echoing the same instance again returns the cached string, and **no hook runs again**.
* `setVar()`, `setBlock()` and `addTranslator()` called after the first render do **not** change the output.
* `mount()` and `mounted()` registered after the first render are **never called**.
* `added()` registered after the component has been attached is **ignored** (the event already fired).

These cases fail silently, which is the main lifecycle pitfall: always register hooks and set variables **before** the first render, typically in the constructor (`added`, `mount`) or inside `mount` (`setVar`).

There is no `unmount`, `detach` or `reset` method. A component is rendered once; use a new instance to render it again with different data.

## Markup-less components

A component stored in a var or a block is rendered even when the template does not use
the corresponding slot. A `Sy\Component\WebComponent` that only contributes CSS/JS can
therefore be attached to a dummy slot that does not exist in the template:

```php
$this->setVar('DUMMY', new MyJsOnlyComponent());
```

The markup produced by the child (usually nothing) is discarded, and its CSS/JS are
merged into its parent and, recursively, into every `WebComponent` ancestor when the
child is rendered. See the
[sy/webcomponent README](https://github.com/syframework/webcomponent#component-without-markup)
for the full pattern and its timing constraints.

## Example

```php
<?php

use Sy\Component;

class A extends Component {

	public function __construct() {
		echo 'A Construct' . PHP_EOL;

		$this->mounted(function () {
			echo 'A Mounted' . PHP_EOL;
		});

		$this->mount(function () {
			echo 'A Mount' . PHP_EOL;
			$this->setVar('SLOT', new B());
		});

		$this->added(function () {
			echo 'A Added' . PHP_EOL;
		});
	}

	public function __toString() {
		echo 'A Render start' . PHP_EOL;
		$res = parent::__toString();
		echo 'A Render end' . PHP_EOL;
		return $res;
	}

}

class B extends Component {

	public function __construct() {
		echo 'B Construct' . PHP_EOL;

		$this->mounted(function () {
			echo 'B Mounted' . PHP_EOL;
		});

		$this->mount(function () {
			echo 'B Mount' . PHP_EOL;
		});

		$this->added(function () {
			echo 'B Added' . PHP_EOL;
		});
	}

	public function __toString() {
		echo 'B Render start' . PHP_EOL;
		$res = parent::__toString();
		echo 'B Render end' . PHP_EOL;
		return $res;
	}

}

echo new A();
```

Result:

```
A Construct
A Render start
A Added
A Mount
B Construct
B Added
B Render start
B Mount
B Mounted
B Render end
A Mounted
A Render end
```

`A Added` is printed inside `A Render start` only because `A` is the root component: it has never been attached to a parent. `B Added` is printed right after `B Construct` because `B` is created inside `A`'s mount callback and attached immediately by `setVar()`.

## When do I need to use these hooks?

The recommended practice is to do all the `setVar` work during the **mount** stage, and to call the translation method (`_()`) there too.

The reason is the way translators are propagated: the translators of a parent are copied onto a child **at attach time**, when `setVar()` or `setBlock()` is called. A component created in the constructor of its parent is therefore attached before the parent has finished its own constructor, and may not receive the translators registered later in that constructor. Values translated in a constructor are computed too early and stay untranslated.

```php
<?php

use Sy\Component;

class MyComponent extends Component {

	public function __construct() {
		$this->addTranslator(__DIR__ . '/lang');
		$this->setTemplateFile(__DIR__ . '/mycomponent.tpl');
		$this->mount(fn() => $this->init());
	}

	private function init() {
		$this->setVars([
			'HELLO'     => $this->_('hello'),
			'WORLD'     => $this->_('world'),
			'COMP_SLOT' => new MyOtherComponent(),
		]);
	}

}

class MyOtherComponent extends Component {

	public function __construct() {
		$this->setTemplateFile(__DIR__ . '/myothercomponent.tpl');

		// Be careful: 'hello' cannot be translated with the translator of MyComponent here,
		// because it is not transmitted yet at the construction stage.
		// Don't translate in the constructor: do it in the mount stage.
		$this->mount(fn() => $this->init());
	}

	private function init() {
		$this->setVar('WORLD', $this->_('world'));
	}

}
```

`MyOtherComponent` is created inside `MyComponent::init()`, which runs during the mount stage: `setVar()` then copies the translators of `MyComponent` onto it, before its own mount callback and therefore before `$this->_('world')` is evaluated.

Translators are copied, not shared:

* A translator added to the parent **after** a child has been attached is **not** transmitted to that child.
* Attaching the same instance several times copies the parent translators several times on it. Avoid attaching one instance in more than one slot.

## Common pitfalls

* **Late configuration is ignored.** `added()` after attach, `mount()`/`mounted()` after the first render, `setVar()` after the first render: no error, no effect.
* **A component added in `mounted` is rendered later.** Components stored in vars or blocks during the `mounted` stage are not part of the sub component render loop that just completed; they are stringified while the parent template is being rendered, i.e. **after** the parent `mounted` callbacks. For a `WebComponent`, its CSS and JS are merged into the parent at that moment, potentially too late for a parent that already collected its assets in `mounted`.
* **A component instance has a single parent.** Attaching the same instance to a second parent updates its parent pointer (used for CSS/JS aggregation) while `Added` does not fire again. Create one instance per use.
* **Translators are fixed at attach time** (see above).
* **No teardown.** There is no unmount/destroy hook and no way to invalidate the cached render. Components holding hook closures are not serializable.
