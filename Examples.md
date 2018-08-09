This page lists various edition setups you could use.

[Existing projects using official edition autoloader.](https://www.npmjs.com/browse/depended/editions)

[Fields glossary.](https://github.com/bevry/editions/wiki/Fields)

[Eventually making this interactive is the goal.](https://github.com/bevry/editions/issues/15)

## JavaScript + ESNext + Require

package.json:

``` json
{
  "main": "es2015/index.js",
  "editions": [
    {
      "description": "Source + ESNext + Require",
      "entry": "source/index.js",
      "syntaxes": ["javascript", "esnext", "require", "arrows", "const", "let", "destructuring"]
    },
    {
      "description": "Babel Compiled + ES2015 + Require",
      "entry": "es2015/index.js",
      "syntaxes": ["javascript", "es2015", "require"]
    }
  ],
  "scripts": {
    "compile": "babel ./source --out-dir ./es2015 --presets es2015"
  },
  "devDependencies": {
    "babel-cli": "^6.6.5",
    "babel-preset-es2015": "^6.6.0"
  }
}
```


### With Editions Loader

index.js:

``` javascript
'use strict'
/** @type {typeof import("./source/index.js") } */
module.exports = require('editions').requirePackage(__dirname, require)
```

package.json:

``` json
{
  "main": "index.js",
  "browser": "es2015/index.js",
  "dependencies": {
    "editions": "^1.0.0"
  }
}
```


## JavaScript + ESNext + Import

package.json:

``` json
{
  "main": "es2015/index.js",
  "jsnext:main": "source/index.js",
  "browser": "es2015/index.js",
  "editions": [
    {
      "description": "Source + ESNext + Import",
      "entry": "source/index.js",
      "syntaxes": ["javascript", "esnext", "import", "arrows", "const", "let", "destructuring"]
    },
    {
      "description": "Babel Compiled + ES2015 + Require",
      "entry": "es2015/index.js",
      "syntaxes": ["javascript", "es2015", "require"]
    }
  ],
  "scripts": {
    "compile": "babel ./source --out-dir ./es2015 --presets es2015"
  },
  "devDependencies": {
    "babel-cli": "^6.6.5",
    "babel-preset-es2015": "^6.6.0"
  }
}
```

### With Editions Loader

index.js:

``` javascript
'use strict'
/** @type {typeof import("./source/index.js") } */
module.exports = require('editions').requirePackage(__dirname, require)
```

package.json:

``` json
{
  "main": "index.js",
  "jsnext:main": "source/index.js",
  "browser": "es2015/index.js",
  "dependencies": {
    "editions": "^1.0.0"
  }
}
```


## CoffeeScript + Require

package.json:

``` json
{
  "main": "es5/index.js",
  "editions": [
    {
      "description": "Source + CoffeeScript + Require",
      "entry": "source/index.coffee",
      "syntaxes": [
        "coffeescript"
      ]
    },
    {
      "description": "Compiled + ES5 + Require",
      "entry": "es5/index.js",
      "syntaxes": ["javascript", "ES5", "require"]
    }
  ],
  "scripts": {
    "compile": "coffee -co ./es5 ./source"
  },
  "devDependencies": {
    "coffee-script": "^1.10.0"
  }
}
```