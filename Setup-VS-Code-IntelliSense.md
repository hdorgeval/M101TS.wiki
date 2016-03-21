VS Code provides IntelliSense for built-in symbols of browsers, Node.js, and virtually all other environments through the use of type definition .d.ts files.

From VS Code Command Palette, open the project's Command Window and type the following command:

_**npm install typings --save-dev**_

The _**--save-dev**_ option means that IntelliSense is a dev dependency for your project. 
It makes sense since you will develop all your App in TypeScript.

Once installed, go back to the VS Code Project's Window and open the package.json file. You should see the following excerpt:

`"devDependencies": {`
    `"tslint": "^3.6.0",`
    `"typescript": "^1.8.9",`
    `"typings": "^0.7.9"`
  `}`

You can change the default behavior of the IntelliSense by adding a Typings configuration file at the root of the folder. This configuration file is named **_typings.json_**.

To initialize this file, go to the project's Command Window and type the following command:

_**typings init**_

Go back to the VS Code Project's Window and open the typings.json file. You should see the following excerpt:

`{`
  `"name": "m101js",`
  `"dependencies": {},`
  `"devDependencies": {}`
`}`

To search for definition .d.ts files of a specific package, type the following command in the the project's Command Window:
_**typings search `<package name>`**_

If this command does not return a result with the exact package name try the following command:

_**typings search `<package name>` --ambient**_


For example to search definition files for Node.js itself, type the following command:

_**typings search node**_

You will have no result for an exact match on node. Then, try the command:

_**typings search node --ambient**_

You receive a list of result with an exact match for node.

### Install IntelliSense for Node.js
In the project's Command Window, type the following command: 
_**typings install node --save --ambient**_

Go back to the VS Code Project's Window and open the typings.json file. You should see the following excerpt:

`{`
  `"name": "m101js",`
  `"dependencies": {},`
  `"devDependencies": {},`
  `"ambientDependencies": {`
    `"node": "github:DefinitelyTyped/DefinitelyTyped/node/node.d.ts#315f5612ceb4de6f1f81f8cf49878084ea3f364a"`
  `}`
`}`


### Install or re-install all definition files declared in typings.json file 
In the project's Command Window, type the following command: 
_**typings install**_


### Setup TypeScript IntelliSense to target either the browser definition files or the main definition files

Each time you install a definition file, you end up with a typings folder at the project's root directory. This folder contains two files: a main.d.ts file and a browser.d.ts.
Each of these files is a summary of all available installed definition files within the project's folder.
These two files are exclusive
You must explicitely tell the Typescript Intellisense and Compiler which one to take. To do this you must modify the excluse section of the tsconfig.json file.
For example if you are developping a server-side App (like a REST API) tsconfig should be similar to the following excerpt:

`{`
    `"compilerOptions": {`
        `...`
    `},`
    `"exclude": [`
        `"node_modules",`
        `"typings/main",`
        `"typings/browser",`
        `"typings/browser.d.ts"`
    `]`
`}`
 



