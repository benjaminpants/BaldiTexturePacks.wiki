HardcodedTexturePackReplacements is a class that can be accessed via the replacements system. It stores the configuration variables for things that couldn't otherwise be done with the replacement system due to implementation details in Plus, such as disabling BSODA rotation and the item select colors.

It has the following variables:
* BSODAShouldRotate: bool (defaults to true)
* ItemSlotBackgroundColor: color (defaults to "1 0 0 1")
* ItemSlotHighlightColor: color (defaults to "1 1 1 1")