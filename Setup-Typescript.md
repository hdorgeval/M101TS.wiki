[Typescript](http://www.typescriptlang.org/) is a de facto standard for developpping js Apps on Server Side with Node.js and on client side with Angular2.

Open the project's Command Window and type the following command:

_**npm install typescript --save-dev**_

The _**--save-dev**_ option means that typescript is a dev dependency for your project. 
It makes sense since you will develop all your App in TypeScript.

Once installed, go back to the VS Code Project's Window and open the package.json file. You should see the following excerpt:

`"devDependencies": {`
    `"typescript": "^1.8.9"`
  `}`

Though you will write your App using the TypeScript language, you need to compile it to plain old JavaScript.
You can change the default behavior of the TypeScript compiler by adding a TypeScript configuration file at the root of the folder. This configuration file is named **_tsconfig.json_**.

To initialize this file, go to the project's Command Window and type the following command:

_**tsc --init**_

Go back to the VS Code Project's Window and open the tsconfig.json file. You should see the following excerpt:

`{`
    `"compilerOptions": {`
        `"module": "commonjs",`
        `"target": "es5",`
        `"noImplicitAny": false,`
        `"sourceMap": false`
    `},`
    `"exclude": [`
        `"node_modules"`
    `]`
`}`


Hover the curso and try to change any field : notice that IntelliSense is doing a great job.

To have a full explanation of the compiler options : [https://github.com/Microsoft/TypeScript/wiki/Compiler-Options](https://github.com/Microsoft/TypeScript/wiki/Compiler-Options)

Note:
If you develop a server-side App (like a REST API) this default configuration file will have a specific content.
If you develop a client-side App with Angular2, this default configuration file will also be specific and different from a server-side App.

For a server-side App tsconfig.json should be like:

`{`
  `"compilerOptions": {`
    `"target": "es6",`
    `"module": "commonjs",`
    `"moduleResolution": "node",`
    `"sourceMap": true,`
    `"emitDecoratorMetadata": true,`
    `"experimentalDecorators": true,`
    `"removeComments": false,`
    `"noImplicitAny": false,`
    `"listFiles": true`
  `},`
  `"exclude": [`
    `"node_modules"`
  `]`
`}`

You must also create a jsconfig.json file at the root of the project folder. 
Setup its content to be:

`{`
    `"compilerOptions": {`
        `"module": "commonjs"`
    `},`
    `"exclude": [`
        `"node_modules"`
    `]`
`}`