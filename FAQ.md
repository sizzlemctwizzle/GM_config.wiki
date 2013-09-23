### Isn't there another version of GM_config on userscripts.org?

Yes, [there is a derivative](http://userscripts.org/scripts/show/49700). I'm one of the co-creators of GM_config and the other is [Joe Simmons](http://userscripts.org/users/23652). In [the beginning](http://userscripts.org/topics/26741) we passed code snippets back and forth using pastebin and Joe eventually hosted [a testers and creators version of the code](http://userscripts.org/scripts/source/49700.user.js?) on [userscripts.org](http://userscripts.org). In an attempt to lighten the load on the site, it was decided to mirror the [official code on Google Code](https://code.google.com/p/gmconfig/). Eventually discovering git and GitHub, the official code was migrated to this repository and removed from Google Code. The day that I decided to take the code in a direction of my own was when Joe added the ability for fields to have children. I disagree with this change because I believe it added an unnecessary amount of complexity for an effect that could be accomplished with CSS. From that point forward we both have been developing separate versions of GM_config on our own. This wiki applies to the official version of GM_config located here. Some similarities may still exist so it can be a valuable reference tool for existing developers in understanding the historical progression of this library. If you have a question about Joe's derivative, you can send him [a message](http://userscripts.org/messages/new?user_id=23652) (requires a userscripts.org account). 

You should also be aware that his version is incorrectly [released under](http://userscripts.org/scripts/version/49700/90649.user.js#) an [incompatible license](http://creativecommons.org/licenses/by-nc/3.0/us/) and [another variation under](http://userscripts.org/scripts/diff/49700/143389) an [incompatible license](http://creativecommons.org/licenses/by-nc-nd/3.0/us/) that forbids you from making derivatives works. The official source here [is licensed for release](/sizzlemctwizzle/GM_config/issues/28) under the [GNU Lesser General Public License](https://raw.github.com/sizzlemctwizzle/GM_config/master/COPYING.LESSER) (which basically means: go ahead and mess with it. Feel free to contribute any changes you make to help improve GM_config).

### Why is GM_config so ugly?

By design the style of GM_config is minimalistic. I'm the type of person who worries more about how something works than how it looks. Plus loading up GM_config with some fancy style rules would IMO encourage users to just leave things the way they are rather than trying to match the look of the site their user script runs on. By giving you something bare-bones, I inspire your inner code monkey to tinker with the panel the way you would a website. However, unlike many websites, everything in the settings panel has its own class or even a unique id. See the [[relevant section|Home#customizing-gm_config]] of the home page for more information on style customization.

### Will you add feature x?

When deciding to add a new feature I ask myself two questions: 1) Is this something that many users will need? 2) Can this be accomplished by a motivated user using currently available means?

I love the idea of someone creating a library that extends GM_config to do complicated things that a few users might want, but I have yet to see something like this.

### Why do I need to pass GM_config.init() an id?

Historically initialization of GM_config was done by passing settings (title, css, fields, event callbacks) directly to init() as arguments and then GM_config would try to figure out what everything was, like trying to detect the difference between a title and css (which are both strings). Not the best way to do things I'll admit. When I decided to make initialization done using JSON, to maintain backwards compatibility, I needed a way to differentiate the new JSON settings object from the fields JSON object of the old style. I decided to use "id" because it would kill two birds with one stone. It encourages users to set their own unique "id" for their instance, which is important if two scripts use GM_config on the same page (because of style rules) and even more important if localStorage is used to store values (since the two scripts would overwrite each other's stored values).

### How do I change the style of the frame?

Yes, the frame (or outermost element of the settings panel) has a style attribute you will likely want to fiddle with. You need to modify the frame once the settings panel has been fully created (or open), since this is when that attribute is set. In an [[onOpen|Event-Callbacks#onopendocument-window-frame]] [[callback function|Event-Callbacks#passing-to-init]] use `GM_config.frame.setAttribute('style', /* what ever you like */ '');`

### How do I get the value of a field while the settings panel is open?
Getting the value of a field in the settings panel is actually easy (by design):
``` js
// getting the saved value
var savedValue = GM_config.get('fieldId');

// getting the value in the settings panel
var currentValue = GM_config.fields['fieldId'].toValue();
```
These values could possibly be different if the user has modified the value but not yet saved the settings. Remember that this will ONLY work when the setting panel IS OPEN, otherwise `toValue()` will return `null`.