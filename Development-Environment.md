### TypeScript

This project uses TypeScript, a way of adding types to JS. TypeScript does not actually add any code to the compiled output, all it does is tell us when we are using variables in the wrong way and help us understand what the output and input types of external functions will be.

[TypeScript](https://www.typescriptlang.org/assets/typescript-handbook.pdf)

### React Developer Tools

This is an immensely useful tool when debugging React code. What this browser extension allows us to do is look inside of the UI and actually see the tree structure of React components. It also lets you see the state, props, and Refs of each component

[React Developer Tools](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi?hl=en)

### Webpack and Babel

JS projects typically uses Webpack and Babel to transform source code into compiled code. Webpack is a way to take your source code, images, and everything else and combine it in a format that the browser can understand and use easily. Babel is a compiler that takes new ES6 features of JS and outputs code that will work on old ES5 versions of JS. At time of writing we output we output the browser code to the frontend/static directory.

Unfortunately there can be significant differences between what browsers support. The following website is a very helpful tool in understanding if you can count on support for a new feature you want to use. This is less important for this specific project, because at time of writing we only need to support Chrome and maybe Firefox and Edge.

[caniuse](https://caniuse.com/)

### How to Build

On Bash just run npm run-script build-bash. This is mean to be equivalent to deleting the build folder and re-building with Webpack. You may have to fiddle around with this on your system to get it to work.