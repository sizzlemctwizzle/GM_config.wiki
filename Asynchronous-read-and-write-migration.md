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

<details>
  <summary><strong>Here's another way to write this</strong></summary>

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
    'init': onInit
  }
});

function onInit() {
  // initialization complete
  // value is now available
  let val = gmc.get('val');
}
```

</details>

<details>
  <summary><strong>Example of how to do this using a <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise"><code>Promise</code></a></strong></summary>

```js
let gmc = new GM_config(
{
  'id': 'ThisConfig',
  'fields': {
    'val_1': {
      'label': 'Value 1',
      'type': 'text'
    },
    'val_2': {
      'label': 'Value 2',
      'type': 'text'
    }
  }
});

// Promise resolves when initialization completes
let onInit = config => new Promise(resolve => {
  let isInit = () => setTimeout(() => 
    config.isInit ? resolve() : isInit(), 0);
  isInit();
});

// Generate a Promise
let init = onInit(gmc);

// Break up get() calls
init.then(() => {
  // initialization complete
  // value is now available
  let val = gmc.get('val_1');
});

init.then(() => {
  // initialization complete
  // value is now available
  let val = gmc.get('val_2');
});
```

</details>

<details>
  <summary><strong>Extra Example:</strong> break up <code>get</code> calls without a Promise</summary>

```js
// Register multiple callbacks as a single callback function
function Callbacks() {
  let hasRun = false;
  let runables = [];
  let next = () => runables.shift();
  let run = function () {
    hasRun = true;
    for (let fn = next(); !!fn; fn = next())
      setTimeout(fn);
  };
  run.add = fn => {
    runables.push(fn);
    if (hasRun) run();
  };
  return run;
}

// Get a single callback function
let onInit = new Callbacks();

let gmc = new GM_config(
{
  'id': 'ThisConfig',
  'fields': {
    'val_1': {
      'label': 'Value 1',
      'type': 'text'
    },
    'val_2': {
      'label': 'Value 2',
      'type': 'text'
    }
  },
  'events': {
    'init': onInit
  }
});

// Break-up get() calls
onInit.add(() => {
  // initialization complete
  // value is now available
  let val = gmc.get('val_1');
});

onInit.add(() => {
  // initialization complete
  // value is now available
  let val = gmc.get('val_2');
});
```

</details>

## Full Impact
<details>
  <summary><strong>This section covers impact on advance usage. Most users can just skip this.</strong></summary><br />

Potential impact on advance usage:
* `getValue`, `setValue`, `log`, `read`, `write`, `save`, and `init` are all asynchronous now (`open` was already asynchronous).
    * `setValue`, `log`, `write`, and `save` can be used like before in most cases.
    * `getValue`, `read`, and `init` are impacted the most.
    * I consider `getValue`, `setValue`, `log`, `read`, and `write` to be internal so I don't count them as a breaking change.
* `save` and `init` are the official API functions that are affected by a breaking change, even though `save` won't be impacted in most usages.
* Although not asynchronous, `get` fails when used before `init` has finished.

The async execution paths are: `init` -> `read` -> `getValue` and `save` -> `write` -> `setValue`. Both `getValue` and `setValue` use a [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise), whereas `read` and `write` use callback functions (last argument).

**Note:** `init` refers to initialization that can be reach via: `GM_config.init`, `GM_config`, `new GM_config`, `GM_configStruct`, `new GM_configStruct` , `configInstance.init`
</details>
