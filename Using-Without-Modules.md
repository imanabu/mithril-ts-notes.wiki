# Using Mithril and Typescript Without Node Modules

* For types use @types/mithril-global instead of @types/mithril
* Create a tsconfig.json file specifically in the directory where you want this style, for example (/public/javascripts).
* Select the JavaScript target and set the module to "none"


      {
        "compilerOptions": {
          /* Basic Options */
          "target": "es5",                          /* Specify ECMAScript target version: 'ES3' (default), 'ES5', 'ES2015', 'ES2016', 'ES2017', 'ES2018', 'ES2019' or 'ESNEXT'. */
          "module": "none",                     /* Specify module code generation: 'none', 'commonjs', 'amd', 'system', 'umd', 'es2015', or 'ESNext'. */
