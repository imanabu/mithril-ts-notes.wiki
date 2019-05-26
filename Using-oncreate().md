# Using oncreate(vnode: VnodeDOM<A, this>)

## Key Concepts

* oncreate's Vnode is a VnodeDOM type. 
* It does not have a .dom member, meaning you cannot capture a created DOM element with this call.
* It provides vnode.attrs which is the attributes of enclosing element.

                    m("input[type=text]",
                        {
                            id: section + i.code,
                            onchange: this.onValueChange,
                            oncreate: (v: m.VnodeDOM<any, any>) => {
                                debugger;
                            },
                            style: "width:40px;",
                            value: i.value.toString(10)
                        }
                    )
