# Using oncreate(vnode: VnodeDOM<A, this>)

## Key Concepts

* oncreate's Vnode is a VnodeDOM type. 
* It (VnodeDOM) has a .dom member, meaning you can capture a created DOM element with this call.
  In the example below "v" captures the attrs.id, attrs.onchange, attrs.style and attrs.value.

                    m("input[type=text]",
                        {
                            id: section + i.code,
                            onchange: this.onValueChange,
                            oncreate: (v: m.VnodeDOM<any, any>) => {
                                my.input = v.dom;
                            },
                            style: "width:40px;",
                            value: i.value.toString(10)
                        }
                    )
