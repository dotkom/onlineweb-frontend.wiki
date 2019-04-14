There are a lot of ways to do both imports and exports in both JavaScript and Typescript, they even differ a little bit between the languages.

## CommonJS: _require();_

Commonly used in NodeJS, and mostly just in JavaScript.
Kinda seen as 'the old way'.

It is also **not** available in the browser!

### importing

Importing with CommonJS is done by using the `require()` function built into NodeJS.

example:
``` typescript
// It supports importing the main module. E.g luxon.
const luxon = require('luxon');

const date = luxon.DateTime.local();

// You can also destructure it to its' inne modules.
const { DateTime } = require('luxon');

const date = DateTime.local();
```

Imports in CommonJS **can be done at runtime**, which is lacking in most other systems. This is because it it only wirks in NodeJS.

This can help us with only loading large/expensive modules when they are needed, instead of keeping all of it in memory.
It can also help with loading modules only if the system we are currently running on is missing a feature, where other systems might have it. See [polyfills and ponyfills]() // TODO: create article about them..
``` typescript
// Modules can be loaded after the system has started running, and used conditionally
if (foo) {
  const { DateTime } = require('luxon');
}
```

### exporting

### Usage in TypeScript

## ES modules: _import, export_

### importing

### exporting

### Usage in typescript

## Webpack

## Preferred structure and ordering of imports