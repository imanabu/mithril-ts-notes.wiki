When you are creating a new Vnode, meaning mostly you are creating a ComponentClass with a view(), you can add oninit() function and it will be called first time the ComponentClass's view is called. Of course anytime you create a Mithril element like m("input"), you can also add oninit() and oncreate() within that node.

But the most confusing part of the signature for oninit() is  actually what the parameter passed to it does.

If you look the signature of oninit() call,

    oninit?(vnode: Vnode<A, this>): any;

The type of Vnode is Vnode<A, this> for oninit(). And the key importance of this is that Vnode<> type *does not contain* "dom" as a member as opposed to VnodeDOM<> type unlike [oncreate()](https://github.com/imanabu/mithril-ts-notes/wiki/Using-oncreate()) does. And the type specifies the type of "state" you can assign or access.

Also important to note,

* Do not syncrhnously change the data model during oninit()
* Do not even attempt to get vnode.dom out of the passed vnode. For oninit() the dom does not exist yet.


