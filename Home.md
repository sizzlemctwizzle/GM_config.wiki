# About GM_config
GM_config is a user script library that allows the user to edit certain saved values through a graphical settings menu. This framework was specifically designed to abstract the creation of this menu so the script author could focus more time on integrating these saved values into their script.

# Including GM_config in your script
There are two ways to include GM_config in a script:
1. If you only intend your script to be used with Greasemonkey you can use [[@require|http://wiki.greasespot.net/Metadata_Block#.40require]]
```js¬
  ··// ==UserScript==¬
  ··// @name               Script Name¬
  ··// @namespace     Script Namespace¬
  ··// @include            http://www.example.com/¬
  ··// @require            http://github.com/sizzlemctwizzle/GM_config/raw/master/gm_config.js¬
  ··// ==/UserScript==¬
  ```
2. If you want your script to be used with other browser that support user scripting, copy the [[current source|http://github.com/sizzlemctwizzle/GM_config/raw/master/gm_config.js]] of GM_config and put it at the beginning of your script.