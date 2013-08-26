## About Fields
Each type of field that GM_config supports allows a different type of value to be saved using the GUI. Each of these fields has a corresponding label and optionally a section header. All fields have default values that will be used if you don't include a default property with your field definition. If you list the "label" property first in the field definition, it will appear to the left of the field, otherwise it will appear to the right. If you don't set a "label" property for the field, then no label element will be added. All fields can also have a "title" property that will show the text as a tooltip when hovering over the field.

## text, int, float
Each of these field types (text, int, float) use an input element with a type of "text". The difference is that GM_config enforces that "int" and "float" fields actually conform to those datatypes, and prevents the user from entering invalid data. Both "int" and "float" types can be prefixed with "unsigned" to ensure the value entered is non-negative.
### text
The default value for the "text" field type is an empty string.
``` js
GM_config.init(
{
  'id': 'GM_config', // The id used for this instance of GM_config
  'fields': // Fields object
  {
    'Name':
    {
      'label': 'Name', // Appears next to field
      'type': 'text', // Makes this setting a text input
      'title': 'Give us your name!', // Add a tooltip (hover over text)
      'size': 100, // Limit length of input (default is 25)
      'default': 'Sizzle McTwizzle' // Default value if user doesn't change it
    }
  }
});
```
### int
The default value for the "int" field type is zero.
``` js
GM_config.init(
{
  'id': 'GM_config', // The id used for this instance of GM_config
  'fields': // Fields object
  {
    'Age':
    {
      'label': 'Age', // Appears next to field
      'type': 'in', // Makes this setting a text input
      'min': 13, // Optional lower range limit
      'max': 122, // Optional upper range limit
      'default': 20 // Default value if user doesn't change it
    }
  }
});
```
### float
The default value for the "float" field type is zero.
``` js
GM_config.init(
{
  'id': 'GM_config', // The id used for this instance of GM_config
  'fields': // Fields object
  {
    'Income':
    {
      'label': 'Income', // Appears next to field
      'type': 'unsigned float', // Makes this setting a text input
      'default': 0 // Default value if user doesn't change it
    }
  }
});
```

## checkbox
This type of field is stored as a boolean value and is displayed as an input element with a type of "checkbox". The default is false.
``` js
GM_config.init(
{
  'id': 'GM_config', // The id used for this instance of GM_config
  'fields': // Fields object
  {
    'Status':
    {
      'label': 'Married', // Appears next to field
      'type': 'checkbox', // Makes this setting a checkbox input
      'default': false // Default value if user doesn't change it
    }
  }
});
```

## select
This type of field is stored as a string and displayed using a dropdown box (a select element with child option elements). The default value is the first option provided in the field definition.
``` js
GM_config.init(
{
  'id': 'GM_config', // The id used for this instance of GM_config
  'fields': // Fields object
  {
    'Work':
    {
      'label': 'Job', // Appears next to field
      'type': 'select', // Makes this setting a dropdown
      'options': ['Carpenter', 'Truck Driver', 'Porn Star'], // Possible choices
      'default': 'Truck Driver' // Default value if user doesn't change it
    }
  }
});
```

## radio
This type of field is stored as a string and displayed using a series of radio elements. The default value is the first option provided in the field definition.
``` js
GM_config.init(
{
  'id': 'GM_config', // The id used for this instance of GM_config
  'fields': // Fields object
  {
    'Gender':
    {
      'label': 'Gender', // Appears next to field
      'type': 'radio', // Makes this setting a series of radio elements
      'options': ['Male', 'Female'], // Possible choices
      'default': 'Male' // Default value if user doesn't change it
    }
  }
});
```
Using the above code, the "Male" and "Female" labels will appear to the right of the radio elements. If you want them to appear to the left, you must provide the options property first:
``` js
...
    'Gender':
    {
      'options': ['Male', 'Female'], // Possible choices
      'label': 'Gender', // Appears next to field
      ...
```

## hidden
This field is stored as a string, will not be seen by the user, and uses an input element with a type of "checkbox". The default value is an empty string. There is no label for this field.
``` js
GM_config.init(
{
  'id': 'GM_config', // The id used for this instance of GM_config
  'fields': // Fields object
  {
    'Secret':
    {
      'type': 'hidden', // Makes this setting a hidden input
      'value': 'Some hidden value' // Value stored
    }
  }
});
```

## button
This field is used to create a clickable button and uses an input element with a type of "button". There is no value stored for this field.
``` js
GM_config.init(
{
  'id': 'GM_config', // The id used for this instance of GM_config
  'fields': // Fields object
  {
    'Button':
    {
      'label': 'Click me!', // Appears on the button
      'type': 'button', // Makes this setting a button input
      'size': 100, // Control the size of the button (default is 25)
      'click': function() { // Function to call when button is clicked
        alert('Button clicked!');
      }
    }
  }
});
```

## Sections
The GM_config panel can optionally be divided into sections. Simply add a "section" property to any field and it, and any fields following it, will be placed into a new section. Each section has a header, and for convenience, each section is put in a dedicated block element (some people have used this to make sections collapsible). The section property can take a one or a two element string array (or just a single string), in which the first string will be used as the heading and the second string will be used as a subheading. Single heading:
``` js
GM_config.init(
{
  'id': 'GM_config', // The id used for this instance of GM_config
  'fields': // Fields object
  {
    'Name':
    {
      'label': 'Name', // Appears next to field
      'section': ['Personal Info About Yourself', 
        'We need this info to do stuff'], // Appears above the field
      'type': 'text', // Makes this setting a text input
      'title': 'Give us your name!', // Add a tooltip (hover over text)
      'size': 100, // Limit length of input (default is 25)
      'default': 'Sizzle McTwizzle' // Default value if user doesn't change it
    }
  }
});
```

## Remove and Reload fields in the GM_config panel

You can actually remove a field from the config panel when it's open (if its value was changed it won't be saved):
``` js
GM_config.fields['fieldId'].remove();
```
You can also change a the value of a field and then reload it with that new value:
``` js
GM_config.fields['fieldId'].value = 'Some value';
GM_config.fields['fieldId'].reload();
```

## Prevent a field's value from being saved

You may want to achieve some type of advanced behavior using a combination of existing field types, rather than going the whole hog and creating your own [[custom type|Fields#custom-field-types]]. For example, you may want to have a text field were users can enter their own CSS (for some purpose) that needs to be validated before it can be saved. 

To accomplish this you set the "save" property on the text field to ``false``. This means that this field is purely visual, but its value won't be saved if altered. You can then attach an [onchange event](http://www.w3schools.com/jsref/event_onchange.asp) listener to this field in the [[onOpen callback|Event-Callbacks#onopendocument-window-frame]] function. Your listener could then validate the field and if it's valid set a hidden field's value, which will be saved. Here is the code for this:
``` js
GM_config.init(
{
  'id': 'GM_config', // The id used for this instance of GM_config
  'fields': // Fields object
  {
    'customCSS': 
    {
      'label': 'Enter CSS',
      'type': 'text',
      'save': false, // This field's value will NOT be saved
      'default': ''
    },
    'validCSS': 
    {
      'type': 'hidden',
      'default': '',
    }
  },
  'events': 
  {
    'init': function() {
      // Setting "value" won't have any effect once the config panel is open
      GM_config.fields['customCSS'].value = GM_config.fields['validCSS'].value;
    },
    'open': function(doc) { 
      customCSS.addEventListener('change', function () {
        // toValue() will get you the current value of any field in the open panel
        var customCSS = GM_config.fields['customCSS'].toValue();

        // Only save valid CSS
        if (/\w+\s*\{\s*\w+\s*:\s*\w+[\s|\S]*\}/.test(customCSS)) {
          // In a hidden field "node" is the input element
          GM_config.fields['validCSS'].node.value = customCSS;
        } else alert('CSS is invalid!');
      }, false);
    }
  }
});
```

### Store an unsaved value separately
Sometimes you need to store a value separately from others managed by GM_config so you can get at it without having to call init(). The best example of this is providing translations of your settings panel. Here is an example of how to get this done: 
``` js
// Retrieve language setting
var lang = GM_config.getValue('lang', 'en');

// Fields in different languages
// You could optimize this to avoid unnecessary repetition
var langDefs = {
  'en': // Fields in English
  {
    'lang':
    {
      'label': 'Choose Language',
      'type': 'select',
      'options': ['en', 'de'],
      'save': false // This field's value will NOT be saved
    }
  },
  'de': // Fields in German
  {
    'lang':
    {
      'label': 'Sprache wählen',
      'type': 'select',
      'options': ['en', 'de'],
      'save': false // This field's value will NOT be saved
    }
  }
};
// Use field definitions for the stored language
var fields = langDefs[lang];

// The title for the settings panel in different languages
var titles = {
  'en': 'Translations Dialog',
  'de': 'Übersetzungen Dialog'
};
var title = titles[lang];

// Translations for the buttons and reset link
var saveButton = {'en': 'Save', 'de': 'Speichern'};
var closeButton = {'en': 'Close', 'de': 'Schließen'};
var resetLink = {
  'en': 'Reset fields to default values', 
  'de': 'Felder zurücksetzen auf Standardwerte'
};

GM_config.init(
{
  'id': 'GM_config', // The id used for this instance of GM_config
  'title': title,
  'fields': fields, // Fields object
  'events':
  {
    'init': function() 
    {
      // You must manually set an unsaved value
      GM_config.fields['lang'].value = lang; 
    },
    'open': function (doc) {
      // translate the buttons
      var config = this;
      doc.getElementById(config.id + '_saveBtn').textContent = saveButton[lang];
      doc.getElementById(config.id + '_closeBtn').textContent = closeButton[lang];
      doc.getElementById(config.id + '_resetLink').textContent = resetLink[lang];
    },
    'save': function(values) { // All unsaved values are passed to save
      for (var id in values) {
        if (id == 'lang' && values[id] != lang) {
          lang = values[id];

          // Use field definitions for the chosen language
          fields = langDefs[lang];
          GM_config.fields['lang'].value = lang;

          // Use the title for the chose language
          title = titles[lang];

          // Re-initialize GM_config for the language change
          GM_config.init({ 'id': 'GM_config', title: title, 'fields': fields });

          // Refresh the config panel for the new language change
          GM_config.close();
          GM_config.open();

          // Save the chosen language for next time
          GM_config.setValue('lang', lang);
        }
      }
    }
  }
});
```
This code will actually translate the config panel immediately if the selected language is changed and saved (other values that have been modified will be saved as well), rather than requiring a page refresh. GM_config can be a very powerful tool, provided you know what you're doing.
## Custom field types

GM_config only provides support for graphical input of some basic datatypes. It may not be able to meet all your needs out of the box. You can create you own custom field types and have GM_config store your data along-side all the other fields. To do this you need to provide a default value for the type along with three functions (toNode, toValue, reset) that allow GM_config to handle the custom type. These custom functions replace the default methods on the field object, so you will have access to the same instance variables as the default methods (check the GM_configField constructor for details). Here is some sample code to get you started:
``` js
GM_config.init(
{
  'id': 'GM_config',
  'fields': 
  {
    'configLink':
    { // All of these properties will be accessible on this.settings
      'type': 'link',
      'label': 'GM_config',
      'href': 'https://github.com/sizzlemctwizzle/GM_config'
    }
  },
  'types':
  {
    // This type displays a static link
    'link': {
      'default': '#', // default value for this type
      'toNode': function() {
        var target = this.settings.target;

        // Store what ever relevant element you need for toValue()
        this.node = this.create('a', {textContent: this.settings.label,
          href: this.settings.href, target: target || '_blank'});

        // This field type is static so it doesn't need to be saved
        this.save = false;

        // toNode() is expected to return a DOM element
        // this is the element that will be appended to the config panel
        // it will also be stored in this.wrapper so you don't always need to return this.node
        return this.node;
      },
      'toValue': function() {
        // toValue() is expect to return a string value
        // this is the value that is stored for this field
        // this value will also be stored on this.value
        // this.node will be null if the config panel is closed
        return this.node ? this.node.href || null;
      },
      'reset': function() {
        // reset() is expected to reset the field to its default
        if (this.node) { 
          this.node.textContent = 'Link';
          this.node.href = this['default'];
        }
      }
    }
  }
});
```