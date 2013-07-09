## About GM_config
GM_config is a user script library that allows the user to edit certain saved values through a graphical settings menu. This framework was specifically designed to abstract the creation of this menu so the script author could focus more time on integrating these saved values into their script.

## Including GM_config in your script
There are two ways to include GM_config in a script:

1. If you only intend your script to be used with Greasemonkey you can use [@require](http://wiki.greasespot.net/Metadata_Block#.40require)
``` js
// ==UserScript==
// @name               Script Name
// @namespace          Script Namespace
// @include            http://www.example.com/
// @require            https://raw.github.com/sizzlemctwizzle/GM_config/master/gm_config.js
// ==/UserScript==
```
You may want to point your @require at the [latest commit](https://raw.github.com/sizzlemctwizzle/GM_config/050978c9d41245b135404a3692ac42418a09be24/gm_config.js) because, as one of my users can attest, sometimes my half-ass changes can unintentionally break something.

2. If you want your script to be used with other browser that support user scripting, copy the [current source](http://github.com/sizzlemctwizzle/GM_config/raw/master/gm_config.js) of GM_config and put it at the beginning of your script.

## Getting Started
The basic concept of GM_config revolves around the concept of "fields". These are a collection of [JSON](http://en.wikipedia.org/wiki/Json) objects that you pass to GM_config to represent values, and the information about these values, that you want GM_config to store and allow the users of your script to edit through the graphical interface. For instance, say I want the user to be able to enter their name so we can give them a personalized greeting each time they run my script. The JSON of that field would look like this:
``` js
'Name':
{
    'label': 'Name', // Appears next to field
    'type': 'text', // Makes this setting a text field
    'default': 'Joe Simmons' // Default value if user doesn't change it
}
```
All I have to do is pass this JSON to the GM_config.init function:
``` js
GM_config.init(
/* Fields object */ 
{
	'Name':
	{
		'label': 'Name', // Appears next to field
		'type': 'text', // Makes this setting a text field
		'default': 'Joe Simmons' // Default value if user doesn't change it
	}
});
```
As you can see, all fields get passed as a collection in the fields object. You can set the label next to the field so your users know they should enter their name here. There is a "type" parameter that lets you specify to GM_config what type of data should go in this field. The field above is a simple text input, but GM_config offers many different data types. This call, as the name implies, initializes GM_config. Once you have passed GM_config the information about all of your fields you can call the "open" method:
``` js
GM_config.open();
```
That function displays the GUI to the user, where in this case they can easily enter their name. They can also save their changed value so that when they open the GUI in the future it will display their name again. How you invoke the open method to show the GUI is completely your responsibility. To gain access to their name programmatically you can use:
``` js
var username = GM_config.get('Name');
```
At the top of of the GUI window GM_config creates, there is a place where you can put some relevant title that lets the user know what this window does. You set this title at the same time you pass your fields to init:
``` js
GM_config.init('Configurable Options Script' /* Script title */,
/* Settings object */ 
{
	'Name': // This would be accessed using GM_config.get('Name')
	{
		'label': 'Name', // Appears next to field
		'type': 'text', // Makes this setting a text field
		'default': 'Joe Simmons' // Default value if user doesn't change it
	}
});
```
Finally, the GUI that GM_config creates is very bare bones. This is intentional since I wanted to leave it up to my users to style things to their liking. Inspect the source of the GUI and you will notice that almost everything has an class and/or unique id. To apply a custom style when the GUI is open, just pass your CSS as a string to the init method just like you did with the title above.

## In conclusion
Well that's the basics to get you up and running. I plan on writing more documentation for advance usage, but until then you can always look at [one of the scripts](http://userscripts.org/groups/68/scripts) that already use GM_config as an example. The best example I've seen so far is probably [uso - Count Issue](http://userscripts.org/scripts/show/69307), so go ahead and give that a look if you want to see all the crazy stuff you can do with GM_config.