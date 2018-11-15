Welcome to the wiki of [editions](https://github.com/bevry/editions). Editions are the best way to produce and consume the JavaScript packages you care about. With editions you can produce packages beautifully, and consume packages perfectly.

**[Watch the talk.](https://youtu.be/IAB8_UlcNWI)**

<a href="https://youtu.be/IAB8_UlcNWI"><img width="855" alt="Talk Thumbnail" src="https://user-images.githubusercontent.com/61148/35380794-40094af4-01f5-11e8-8123-71a8dd2f17b4.png"></a>


## Why Editions

JavaScript production and consumption has gotten difficult over the years.

JavaScript production use to be as easy as publishing your source code, which worked across all environments, with a few minor tweaks. Consumption was as easy as including the package, and you are done.

These days, code may be run anywhere, in all sorts of browsers, desktop environments, and devices, of varying capabilities, not always known by the producer. JavaScript has also evolved, incorporating a lot of modern features that save developers time, but not supported accross all possible environments - either requiring abstinence of time saving features, or eliminating environment support, or compilation on either the producer or consumer side - this is all complex and difficult to manage.

Editions comes in to solve this problem, elegantly, and in a standardised way, that works with current environments and development setups. Producers are able to produce their packages in their ideal configurations, then publish the package with multiple editions for the consumers to consume at their digression. Consumers are made aware of this through automated README updates, and can select the exact edition that meets their exact needs - and by default, the best edition for the environment can be automatically loaded. All the complexity of modern JavaScript publishing is solved, for the consumer and publisher.

Not convinced? Here is a precise comparison between the options that have been practised over the years.

<table>
<thead><tr>
    <th></th>
    <th>Publishing Legacy Code</th>
    <th>Publishing Modern Code</th>
    <th>Publishing Compiled Code</th>
    <th>Publishing Editions</th>
</tr></thead>
<tr>
    <th>Published source code</th>
    <td><strong>Yes</strong></td>
    <td><strong>Yes</strong></td>
    <td>No</td>
    <td><strong>Yes</strong></td>
</tr>
<tr>
    <th>Published compiled code</th>
    <td>No</td>
    <td>No</td>
    <td><strong>Yes</strong></td>
    <td><strong>Yes</strong></td>
</tr>
<tr>
    <th>Source and compiled code is published</th>
    <td>No</td>
    <td>No</td>
    <td>Yes, however is difficult and non-standardised</td>
    <td><strong>Yes</strong></td>
</tr>
<tr>
    <th>Producers can make use of modern features (e.g. esnext, babel)</th>
    <td>No</td>
    <td>Yes, however at the cost of environments that don’t support those features</td>
    <td><strong>Yes</strong></td>
    <td><strong>Yes</strong></td>
</tr>
<tr>
    <th>Consumers can make use of modern features (e.g. es modules, flow type)</th>
    <td>No</td>
    <td>Yes, however at the cost of consumers that don’t support those features</td>
    <td>Yes, however is difficult and non-standardised</td>
    <td><strong>Yes</strong></td>
</tr>
<tr>
    <th>Consumption always runs latest compatible code</th>
    <td>No, legacy code always used, even on modern environments</td>
    <td>No, modern code may not be compatible with legacy environments</td>
    <td>Yes, however is difficult and non-standardised</td>
    <td><strong>Yes, loaders can automatically load appropriate edition for target environment</strong></td>
</tr>
<tr>
    <th>Legacy bloat consumed on modern environments</th>
    <td>Yes</td>
    <td><strong>No</strong></td>
    <td>No, however is difficult and non-standardised</td>
    <td><strong>No</strong></td>
</tr>
<tr>
    <th>Modern features could break legacy consumption</th>
    <td><strong>No</strong></td>
    <td>Yes</td>
    <td><strong>No</strong></td>
    <td><strong>No</strong></td>
</tr>
<tr>
    <th>Fixing legacy consumption breaks is easy</th>
    <td>No, likely requires manual code changes or polyfill</td>
    <td>No, likely requires code rewrite or compilation</td>
    <td><strong>Yes, change is a compiler flag</strong></td>
    <td><strong>Yes, change is a compiler flag</strong></td>
</tr>
<tr>
    <th>Consumers informed about this</th>
    <td>Yes, however is difficult and non-standardised</td>
    <td>Yes, however is difficult and non-standardised</td>
    <td>Yes, however is difficult and non-standardised</td>
    <td><strong>Yes, renderers automatically inform consumers of their options</strong></td>
</tr>
</table>


## Defining Editions

An edition is each copy of your code for each environment you wish to target. For instance, your source code is your source edition, which could make use of the latest development techniques to save you time. You could then compile your source code into another edition to work with a more broader set of environments than just the latest ones.

Editions go inside the `editions` property of your `package.json` file, which is an array. Each edition is an object that contains an `entry` property at the minimum, and then an optional `tags` array of properties about that edition, it can also include an optional `description` property describing that edition. A package can include as many editions as it wishes.

``` json
{
  "editions": [
    {
      "description": "esnext source code with require for modules",
      "directory": "source",
      "entry": "index.js",
      "tags": [
        "javascript",
        "esnext",
        "require"
      ],
      "engines": {
        "node": ">=6",
        "browsers": false
      }
    },
    {
      "description": "esnext compiled for browsers with require for modules",
      "directory": "edition-browsers",
      "entry": "index.js",
      "tags": [
        "javascript",
        "require"
      ],
      "engines": {
        "node": false,
        "browsers": "defaults"
      }
    },
    {
      "description": "esnext compiled for node.js >=0.8 with require for modules",
      "directory": "edition-node-0.8",
      "entry": "index.js",
      "tags": [
        "javascript",
        "require"
      ],
      "engines": {
        "node": true,
        "browsers": false
      }
    }
  ]
}
```

Editions are listed in descending order of preference. The most preferred edition to be loaded should be the first, which should be your source code.

[Available tags.](https://github.com/bevry/editions/wiki/Tags)

[Example edition setups.](https://github.com/bevry/editions/wiki/Examples)

[View the latest Edition specification.](http://master.editions.bevry.surge.sh/docs/global.html#Edition)


## Consuming Editions

Editions can be consumed in multiple ways, here are the options:

### Default Edition

If producers only want one edition to be used by default, they can specify the default edition via the standard `main` property of the `package.json` file:

``` json
{
  "main": "edition-node-0.8/index.js"
}
```

### Automatic Edition

If producers want consumers to automatically load the best edition for their particular environment, they can:

1. Install this package via `npm install --save editions`

1. Create a `index.js` loader script that uses this package's auto loader script:

  ``` javascript
  'use strict'
  /** @type {typeof import("./source/index.js") } */
  module.exports = require('editions').requirePackage(__dirname, require)
  ```

1. Set the `package.json` property `main` to our loader script `index.js` via:

  ``` json
  {
    "main": "index.js"
  }
  ```

If you also have a binary file like `some-edition/bin.js`, you can also autoload it via:

1. Create a `bin.js` loader script that uses this package's auto loader script:

  ``` javascript
  #!/usr/bin/env node
  'use strict'
  /** @type {typeof import("./source/bin.js") } */
  module.exports = require('editions').requirePackage(__dirname, require, 'bin.js')
  ```

1. Set the `package.json` property `bin` to our bin loader script `bin.js`

  ``` json
  {
    "bin": "bin.js"
  }
  ```

If you also have a test file, like `some-edition/test.js`, you can also autoload it via:

1. Set the `package.json` property `scripts.test` via:

  ``` json
  {
    "scripts": {
      "test": "node --harmony -e \"require('editions').requirePackage(process.cwd(), require, 'test.js')\""
    }
  }
  ```

Or use the same technique as earlier:

1. Create a `test.js` loader script that uses this package's auto loader script:

  ``` javascript
  'use strict'
  /** @type {typeof import("./source/test.js") } */
  module.exports = require('editions').requirePackage(__dirname, require, 'test.js')
  ```

1. Set the `package.json` property `scripts.test` to run our `test.js` loader

  ``` json
  {
    "scripts": {
      "test": "node --harmony ./test.js"
    }
  }
  ```

### Manual Edition

If consumers who are informed about the editions of the package wish to include a specific edition, they can do so via:

``` javascript
require('your-package/the-edition-entry')
```

### Browser Edition

No special configuration is needed for things like browserify, webpack, and rollup, they will already work with any of the existing configurations above. However as a producer you may desire to specify exactly which loaders should use which editions; this is entirely possible! and another reason why editions are awesome! Learn more about supporting different targets and bundlers via [Fields](https://github.com/bevry/editions/wiki/Fields) or via [Examples](https://github.com/bevry/editions/wiki/Examples).


## Displaying Editions

If producers wish to inform consumers of the editions they provide, they can utilise [projectz](https://github.com/bevry/projectz) to turn `<!-- INSTALL -->` within your `README.md` into information about your editions. Which would produce readme output similar to:

> ## Editions
> 
> - `require('project')` aliases `require('project/es2015')`
> - `require('project/source')` is Source + [ESNext](https://babeljs.io/docs/learn-es2015/) + [Require](https://nodejs.org/dist/latest-v5.x/docs/api/modules.html) + [Flow Type](http://flowtype.org) [Comments](http://flowtype.org/blog/2015/02/20/Flow-Comments.html)
> - `require('project/es2015')` is [Babel](http://babel.io) Compiled + [ES2015](http://babeljs.io/docs/plugins/preset-es2015/) + [Require](https://nodejs.org/dist/latest-v5.x/docs/api/modules.html)

Or when utilising the autoloader:

> ## Editions
> 
> - `require('project')` aliases `require('project/index.js')` which uses [editions](https://github.com/bevry/editions) to automatically select the correct edition for the consumers environment
> - `require('project/source')` is Source + [ESNext](https://babeljs.io/docs/learn-es2015/) + [Require](https://nodejs.org/dist/latest-v5.x/docs/api/modules.html) + [Flow Type](http://flowtype.org) [Comments](http://flowtype.org/blog/2015/02/20/Flow-Comments.html)
> - `require('project/es2015')` is [Babel](http://babel.io) Compiled + [ES2015](http://babeljs.io/docs/plugins/preset-es2015/) + [Require](https://nodejs.org/dist/latest-v5.x/docs/api/modules.html)


## More?

[View the latest Edition specification.](http://master.editions.bevry.surge.sh/docs/global.html#Edition)

[View the latest Autoloader API Documentation.](http://master.editions.bevry.surge.sh/docs/)

[Check out existing packages that use the official Autoloader.](https://www.npmjs.com/browse/depended/editions)

[Check out how editions fits in with existing fields and bundlers such as rollup.](https://github.com/bevry/editions/wiki/Fields)

[Check out some example editions setups for your inspiration.](https://github.com/bevry/editions/wiki/Examples)

[Check out tag that people are already utilising for their editions.](https://github.com/bevry/editions/wiki/Tags)