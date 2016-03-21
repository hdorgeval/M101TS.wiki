TSLint is a code quality tool for TypeScript.

From VS Code Command Palette, open the project's Command Window and type the following command:

_**npm install tslint --save-dev**_

The _**--save-dev**_ option means that tslint is a dev dependency for your project. 
It makes sense since you will develop all your App in TypeScript.

Once installed, go back to the VS Code Project's Window and open the package.json file. You should see the following excerpt:

`"devDependencies": {`
    `"tslint": "^3.6.0",`
    `"typescript": "^1.8.9"`
  `}`

You can change the default behavior of the TSLint by adding a TSLint configuration file at the root of the folder. This configuration file is named **_tslint.json_**.

To initialize this file, go to the project's Command Window and type the following command:

_**tslint --init**_

Go back to the VS Code Project's Window and open the tslint.json file.

A sample configuration file with all options is available at [https://github.com/palantir/tslint/blob/master/docs/sample.tslint.json](https://github.com/palantir/tslint/blob/master/docs/sample.tslint.json). 

To get a description of available options : [https://www.npmjs.com/package/tslint](https://www.npmjs.com/package/tslint)

