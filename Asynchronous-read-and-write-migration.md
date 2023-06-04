# Intro
This page covers the general and full impact on users of GM_config due to the switch to asynchronous reading and writing of stored values. This is a direct result of supporting the [Greasemonkey 4+ APIs](https://www.greasespot.net/2017/09/greasemonkey-4-for-script-authors.html). Why did your script seem to be working just fine in Greasemonkey? GM_config had been falling back to [`localStorage`](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage) in Greasemonkey, so it wouldn't _seem_ like there was an impact.

Firstly, remember to use the proper `@grant` lines in the your script metadata:
``` js
// ==UserScript==
// @name               Script Name
// @namespace          Script Namespace
// @require            https://openuserjs.org/src/libs/sizzle/GM_config.js
//
// Legacy GM3 support
// @grant              GM_getValue
// @grant              GM_setValue
// Current GM4 support
// @grant              GM.getValue
// @grant              GM.setValue
// ==/UserScript==
```

## General Impact
**Note:** _Code examples use initialization via the constructor, but `GM_config.init` is still fully supported._

Initialization is now done asynchronously, which means this will **_no longer_** work:
```js
let gmc = new GM_config(
{
  'id': 'ThisConfig',
  'fields': {
    'val': {
        'label': 'Value',
        'type': 'text'
    }
  }
});
// initialization is not complete
// value is not yet available
let val = gmc.get('val');
```
Now `get` needs to be moved into the `init` event callback function:
```js
let gmc = new GM_config(
{
  'id': 'ThisConfig',
  'fields': {
    'val': {
        'label': 'Value',
        'type': 'text'
    }
  },
  'events': {
    'init': () => {
      // initialization complete
      // value is now available
      let val = gmc.get('val');
    }
  }
});
```
Another way to write this is:
```js
let gmc = new GM_config(
{
  'id': 'ThisConfig',
  'fields': {
    'val': {
        'label': 'Value',
        'type': 'text'
    },
    'events': {
        'init': onInit
    }
  }
});

function onInit() {
    // initialization complete
    // value is now available
    let val = gmc.get('val');
}
```
Using a [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise):
``` js
let onInit = new Promise((resolve) => { resolve(); });
let gmc = new GM_config(
{
  'id': 'ThisConfig',
  'fields': {
    'val': {
        'label': 'Value',
        'type': 'text'
    }
  },
  'events': {
    'init': onInit
  }
});
onInit.then(() => {
  // initialization complete
  // value is now available
  let val = gmc.get('val');
});
```

And finally, written using `this`:
```js
let onInit = function() {
  let gmc = this;
  
  // initialization complete
  // value is now available
  let val = gmc.get('val');
};

let gmc = new GM_config(
{
  'id': 'ThisConfig',
  'fields': {
    'val': {
        'label': 'Value',
        'type': 'text'
    }
  },
  'events': {
    'init': onInit
  }
});
```

## Full Impact
**This section covers impact on advance usage. Most users can just skip this.**

There is a greater impact that may affect more advance usage:
* `getValue`, `setValue`, `log`, `read`, `write`, `save`, and `init` are all asynchronous now (`open` was already asynchronous).
    * `setValue`, `log`, `write`, and `save` can be used like before in most cases.
    * `getValue`, `read`, and `init` are impacted the most.
    * I consider `getValue`, `setValue`, `log`, `read`, and `write` to be internal so I don't count them as a breaking change.
* `save` and `init` are the official API functions that are affected by a breaking change, even though `save` won't be impacted in most usages.
* Although not asynchronous, `get` fails when used before `init` has finished.

The async execution paths are: `init` -> `read` -> `getValue` and `save` -> `write` -> `setValue`. Both `getValue` and `setValue` use a [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise), whereas `read` and `write` use callback functions (last argument).

**Note:** `init` refers to initialization that can be reach via: `GM_config.init`, `GM_config`, `new GM_config`, `GM_configStruct`, `new GM_configStruct` , `configInstance.init` 