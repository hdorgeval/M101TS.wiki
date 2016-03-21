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

_**typings --init**_

Go back to the VS Code Project's Window and open the typings.json file.