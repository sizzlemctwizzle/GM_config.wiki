## GM_config Internal Documentation
The pages listed here are purely for documenting the guts of GM_config. This documentation is not intended for those who wish to use GM_config as a library, but rather those who want join the in the development of GM_config and help improve it.
***
* [[GM_configStruct]] - The constructor for the main object users user to interact with GM_config.
    * Prototype methods
        * [[init|GM_configStruct#init]] - Allow support for old api usage. It just calls [[GM_configInit]] now.
        * [[open|GM_configStruct#open]] - Does all the DOM building and paints the GUI to the [[frame|GM_configStruct#frame]].
        * [[save|GM_configStruct#save]] - Reads in all the values from the GUI and saves them to persistent storage.
        * [[close|GM_configStruct#close]] - Removes the GUI from the page.
        * [[set|GM_configStruct#set]] - API method for directly setting one of the values stored internally.
        * [[get|GM_configStruct#get]] - API method for directly accessing one of the values stored internally.
        * [[write|GM_configStruct#write]] - Writes all field values to persistent storage.
        * [[read|GM_configStruct.#read]] - Reads all field values from persistent storage.
        * [[reset|GM_configStruct#reset]] - Makes all fields in the GUI return to their previously saved values.
        * [[create|GM_configStruct#create]] - A helper function that allows for easy creation of DOM Elements.
        * [[center|GM_configStruct#center]] - Keeps the GUI centered in the window when the window is re-sized.
        * [[remove|GM_configStruct#remove]] - A helper function to remove an element from the DOM.
    * Prototype properties
        * [[onOpen|GM_configStruct#onOpen]] - A callback method that is called on the GUI has been painted to the [[frame|GM_configStruct.prototype.frame]].
        * [[onSave|GM_configStruct#onSave]] - A callback method that is called once field values have been written to persistent storage.
        * [[onClose|GM_configStruct#onClose]] - A callback method that is called once the GUI has been removed from the page.
        * [[onReset|GM_configStruct#onReset]] - A callback method that is called once the fields in the GUI have been restored to their previously saved values.
        * [[id|GM_configStruct#id]] - A unique id for this instance of [[GM_configStruct]].
        * [[fields|GM_configStruct#fields]] - Where we store the collection of [[GM_configField]] objects.
        * [[title|GM_configStruct#title]] - The title text used for the GUI.
        * [[css|GM_configStruct#css]] - The object we use to store both the basic and custom css for the GUI.
* [[GM_configInit]] - The function we use to initialize a newly created GM_configStruct object.