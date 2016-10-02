# From Scratch Setup

1. Install Dependencies
```bash
npm install --save-dev eslint
npm install --save-dev eslint-plugin-flowtype-errors
npm install --save-dev babel
npm install --save-dev babel-eslint
npm install --save-dev babel-plugin-transform-flow-strip-types
```
2. Configure

Create a `.babelrc` with:
```js
{
  "plugins": ["transform-flow-strip-types"]
}
```

Create a `.flowconfig` with:
```
[ignore]
.*/node_modules/fbjs/.*
.*/git/.*
```

Create a `.eslintrc` with:
```js
{
  "parser": "babel-eslint",
  "rules": {
    "flowtype-errors/show-errors": 2
  },
  "plugins": [
    "flowtype-errors"
  ]
}
```
