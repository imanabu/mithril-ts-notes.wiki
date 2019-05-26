Mithril recently removed m.withAttr() call. This was especially useful in TypeScript situations.

The reason for the removal is likely because m.withAttr() actually increases the number of characters in your code to do the same thing, especially for straight JS users, 

    function(e) { let t = e.target.value; }
    // Compared with this.
    m.withAttr("value", function(e) { let t = e; }

You could, in TS,

    onValueChange = (e: any) => { const myValue = e.target.value; }

Or if you are type conscious, you could,

    onValueChange = (event: Event) => {
        const e = event.target as HTMLInputElement;
        const myValue = e.value;