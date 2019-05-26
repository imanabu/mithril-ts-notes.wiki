# Using Mithril and Typescript Without Node Modules

* For types use @types/mithril-global instead of @types/mithril
* Create a tsconfig.json file specifically in the directory where you want this style, for example (/public/javascripts).
* Select the JavaScript target and set the module to "none"


    {
      "compilerOptions": {
        /* Basic Options */
        "target": "es5",
        "module": "none"
        ...