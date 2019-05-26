> Personally, using state in TypeScript class is not as useful since you can do a class based construct.
> and just create class's public and private members. 

Each Vnode has the property state. So you could set up the state for the entire View's "this" value will be the state you assigned in oninit(). For example,

First you will create a ClassComponent like this;

    class MyCompo implements m.ClassComponent<INameAndPhone> {

Then assign your own state object to the state

    oninit = (n: m.Vnode<INameAndPhone, any>) => {
        n.state = { user: "tokunaga", phone: "123-456-7890" } as INameAndPhone;

If you do as above when the view() is called and provided you have created a function(), and not an arrow functions like view = () => {}, then "this" will become the state object. In my example here, it will be the INameAndPhone object.

    public view(n: m.Vnode<INameAndPhone>) {
        const my = this;



