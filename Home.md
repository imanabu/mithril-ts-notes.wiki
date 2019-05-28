# Welcome to My mithril-ts-notes Wiki!

Do you want to use Mithril.js but hesitating as it does not explicitly support TypeScript? 
With it's simplicity, and with its @types declaration, always updated, you can leap the full benefit of
Mithril.js while coding in TypeScript. 

Much of our web apps are implemented in Mithril.js with TypeScript. We like the combination because
TypeScript allows us to take a full advantage of IDE driven type based coding with Visual Studios and IntelliJ, letting us implement 
readable and maintainable code base.

Before you dive in further visit the [Mithril.js Document](https://mithril.js.org/) first.

## Using Mithril and Typescript

* [Using With and Without Modules](https://github.com/imanabu/mithril-ts-notes/wiki/Using-Without-Modules)
* [A Real TS Example for a Component](https://github.com/imanabu/mithril-ts-notes/blob/master/ExampleCompo.ts)
* [m.withAttr() Deprecated or Removed? Now What?](https://github.com/imanabu/mithril-ts-notes/wiki/m.withAttr()-Removed,-Now-What%3F)
* [Working with Mocha Testing](https://github.com/imanabu/mithril-ts-notes/wiki/Working-with-Mocha-Unit-Test)

## Working with Lifecycle Methods

* Using [oninit](https://github.com/imanabu/mithril-ts-notes/wiki/Using-oninit()-LifeCycle-Method)
* Using [oncreate](https://github.com/imanabu/mithril-ts-notes/wiki/Using-oncreate())

## Vnode State

Ever wondered why there is a `<T>` in the ComponentClass declaration? Here is my explanation.

* [Using VNode State and ClassCompnent T](https://github.com/imanabu/mithril-ts-notes/wiki/Using-VNode-State-and-ClassCompnent-T-)

## When Typed vnode.attr Becomes Relevant?

Again, in most OO development with TypeScript this is much less of an issue but there is one place you might
be interested to use the types.

That's when you use the route.set("foo/:bar");

The "bar" part comes out as a vnode.attr.bar when your Component's oninit() or oncreate() is called. In this case you could cast vnode.attr to a specific type. 
