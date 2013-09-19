### Isn't there another version of GM_config on userscripts.org?

Yes, [there is](http://userscripts.org/scripts/show/49700). I'm one of the co-creators of GM_config and the other is [Joe Simmons](http://userscripts.org/users/23652). In [the beginning](http://userscripts.org/topics/26741) we past code back and forth using pastebin and Joe hosted [the code](http://userscripts.org/scripts/source/49700.user.js?) on [userscripts.org](http://userscripts.org). In an attempt to lighten the load on the site, I decided to mirror the code on Google Code. Eventually, I discovered git and GitHub, and migrated the code here. The day that I decided to take the code in a direction of my own was when Joe added the ability for fields to have children. I disagree with this change because I believe it added an unnecessary amount of complexity for an effect that could be accomplished with CSS. From that point forward we both have been developing separate versions of GM_config on our own. This wiki applies to my version of GM_config. If you have a question about Joe's, you can send him [a message](http://userscripts.org/messages/new?user_id=23652) (requires a userscripts.org account). 

You should also be aware that his version is released under a [different license](http://creativecommons.org/licenses/by-nc-nd/3.0/us/) that forbids you from making derivatives works (which technically means you can't even use his version because your resulting script would a derivative work, but I'm sure he's unaware of this and is fine with you using his version). My version is released under the [GNU Lesser General Public License](https://raw.github.com/sizzlemctwizzle/GM_config/master/COPYING.LESSER) (which basically means: go ahead and mess with it, just share any changes you make to GM_config). Unfortunately, because of the incompatibility of our respective licenses, we can no longer share code with each other.

### Why is GM_config so ugly?

By design the style of GM_config is minimalistic. I'm the type of person who worries more about how something works than how it looks. Plus loading up GM_config with some fancy style rules would IMO encourage users to just leave things the way they are rather than trying to match the look of the site their user script runs on. By giving you something bare-bones, I inspire your inner code monkey to make you want to tinker with the panel the way you would a website. However, unlike many websites, everything in the settings panel has its own class or even a unique id. See the [[relevant section|Home#customizing-gm_config]] of the home page for more information on style customization.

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