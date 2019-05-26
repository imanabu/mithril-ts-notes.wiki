# Using Mithril with Typescript With Modules

* Write code exactly as you would with Node.js server code. Using import, export and require.
* Be sure that your tsconfig.json file has `"module"` attribute set as "commonjs"
* You would need to use `browserify` or `webpack`, and that means you should put all build
  instructions in your package.json and you need to pack them each time you change the code!

# Using Mithril and Typescript Without Node Modules

While module based is great, non-module based has a big advantage of not requiring you to assemble 
modules using `webpack` or `browserify`. That means when you edit the code and compile that single
file and refresh the browser, you instantly have the update of the code! So relatively small project
this might be the way to go.

* For types use @types/mithril-global instead of @types/mithril
* Note that `class` starts without `export`
* It's absolutely important that you do not have any `import` or `export` statements in the code.
  Typescript determines (along with the tsconfig.json) that a source is a module or not by looking at
  the presence of `import` and `export`.
  If you accidentally have `import` or `export` , Typescript may warn you or compile the code as a module. 
* Create a tsconfig.json file specifically in the directory where you want this style, for example (/public/javascripts).
* Select the JavaScript target and set the module to "none"


      {
        "compilerOptions": {
          /* Basic Options */
          "target": "es5",                          /* Specify ECMAScript target version: 'ES3' (default), 'ES5', 'ES2015', 'ES2016', 'ES2017', 'ES2018', 'ES2019' or 'ESNEXT'. */
          "module": "none",                     /* Specify module code generation: 'none', 'commonjs', 'amd', 'system', 'umd', 'es2015', or 'ESNext'. */
