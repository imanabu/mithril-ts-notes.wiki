> Personally, I never had to rely on Vnode States. TypeScript and latest JS lets you do strictly Object Oriented
> programming using Classes. You can simply create public and private values in the class and
> directly access them as that object's state and rely on closures. However, in functional paradigm, the ability to associate
> the state data of the caller might become useful. If you are only interested in OO paradigm, you can
> easily omit the type parameter or specifically say *ClassComponet<any>* or *ClassComponent<{}>* (this is
> required in non-module style).

Each Vnode can have a property state and that state is delivered as "this" when other Vnodes are derived from it. For example, when a view() is called.

> Note "this" only works with a full function and not with an arrow function like () => {}.

So you could set up the state for the entire View's "this" value will be the state you assigned in oninit(). For example,

First you will create a ClassComponent like this;

    class MyCompo implements m.ClassComponent<INameAndPhone> {

Then assign your own state object to the state

    oninit = (n: m.Vnode<INameAndPhone, any>) => {
        n.state = { user: "tokunaga", phone: "123-456-7890" } as INameAndPhone;

If you do as above when the view() is called and provided you have created a function(), and not an arrow functions like view = () => {}, then "this" will become the state object. In my example here, it will be the INameAndPhone object.

    public view(n: m.Vnode<INameAndPhone>) {
        const my = this;

