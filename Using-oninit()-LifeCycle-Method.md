When you are creating a new Vnode, meaning mostly you are creating a ComponentClass with a view(), you can add oncreate() function and it will be called first time the ComponentClass's view is called. Of course anytime you create a Mithril element like m("input"), you can also add oninit() and oncreate() within that attribute.

But the most confusing part of the signature is what does it do?

If you look the signature of oninit() call,

    oninit?(vnode: Vnode<A, this>): any;

The type of Vnode is Vnode<A, this>. And the key importance of this is that Vnode<> type *does not contain* "dom" as a member as opposed to VnodeDOM<> type unlike [oncreate()](https://github.com/imanabu/mithril-ts-notes/wiki/Using-oncreate()) does. And the type specifies the type of "state" you can assign or access.

