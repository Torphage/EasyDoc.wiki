# Usage

## Intro

The following page will explain how to use EasyDoc in detail with more direct examples. Complete examples will not be featured in this page but is available at the [Samples](https://github.com/Torphage/EasyDoc/wiki/Samples) page, instead this page will focus more towards the usage.

Some important notes:

- Since EasyDoc is generating the documentation from the syntax files dynamically there is an endless of possible results that the program will make, this page will only show some examples. The output is not the focus here.
- What the syntax file can include, in terms of syntax types (variables, placeholders, etc.), depends on some configurations but also what variables is available to EasyDoc. 
- The configuration includes many important features that's required to use in order to achieve EasyDoc's all features. 

## Activation Event

In order to use EasyDoc 1 out of 4 possible activation events have be used. All of them performs the same function so it's free to use switch between all of them at any given time, no configurations required in order to switch between them. 

Even if there are 4 activation events 3 of them function the same in the source code while the forth one functions differently, it has different requirements for activation but has no menu instead.

### `Command`

3 of the activation events is calling the same command. The 3 different activation event can be activated through..

- the editor menu, you can open this by right clicking anywhere on the editor, from there you simply press the label named `EasyDoc`.
- the command palette. By pressing `Ctrl + Shift + P` you open the command palette, form there you can search for `EasyDoc` and press enter.
- activating the keybinding for EasyDoc, defaulted to `Ctrl + Shift + Alt + Z` but can be changed in the vscode configurations.

### `Typing`

The last activation event is activated by only typing. What you need to type is different for every syntax file, the default is `$$$` but can be changed in the vscode configurations. It is highly encouraged to change this for every syntax file if you ever want to use this method. After typing what is specified all you need to do after is to press enter.

## Activation Requirements

Depending on what type of documentation specified in the configurations the requirements for activating increases. The configuration is called `EasyDoc.docType` and determines what type of documentation is to be generated. Below will be the requirements for each currently supported documentation type.

### `Block`

If `block` is specified in `EasyDoc.docType` the documentation can be activated anywhere and anytime. What this documentation type is drawn back by is the lack of variables that is supported. At the current stage there is no variables supported at all.

### `Function`

If `function` is specified in `EasyDoc.docType` the documentation is heavily limited to where it can be used. It can only be activated when the cursor is on the same line as the function if the activation type is of `command`. If the activation type is of `typing` it depends on the configuration `EasyDoc.commentAboveTarget`, if that configuration is set to true your cursor needs be on the line above the function definition and if the it's set to false the cursor needs to be below the function definition.