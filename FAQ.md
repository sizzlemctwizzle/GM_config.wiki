### Why is GM_config so ugly?

By design the style of GM_config is minimalistic. I'm the type of person who worries more about how something works than how it looks. Plus loading up GM_config with some fancy style rules would IMO encourage users to just leave things the way they are rather than trying to match the look of the site their user script runs on. By giving you something bare-bones, I inspire your inner code monkey to make you want to tinker with the panel the way you would a website. However, unlike many websites, everything in the settings panel has its own class or even a unique id. See the [[relevant section|Home#customizing-gm_config]] of the home page for more information on style customization.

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