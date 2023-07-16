# FNS_Toolbar

<IMAGE>

The toolbar installs automatically when the component is dropped onto a project or at startup of the project. Below is the description of the tools from left to right found in the toolbar.

## tools_ui

Clicking this will open collection of tools that have some minimal user interface. They are accessible through the UI tabs. 
Right-clicking on the tabs will open further customization of the respective tool (very important for midi/oscMapper configuration).
The tabs can also be re-ordered by drag-dropping, and you can also add new tabs easily by parenting a container to `/FunctionStore_tools/tools_ui`.

## op_store

This component is a modified version of `AlphamoonBase.berlin`'s [op_store](). You can drag and drop any operator or component from your network to this UI.
After that you can reference the dropped OP/COMP with a **Shortcut** of the Shortcut column.

The tool itself has a global shortcut of `STORE`, so drag-and-dropping a `KinectCHOP` named `kinect1` from `/SENSORS/KINECT/kinect1` onto the UI, you can easily reference that operator as follows: `op.STORE.Kinect`
You can also drag and drop from the operator column onto your network editor to place a **Select OP** of the OP! You can also use the buttons on the right to: Open a viewer, Open parameters, Open a floating network at the referenced operator location.

This tool is a good way to keep clean references to project-wide operators, similar to Global OP Shortcuts, but for operators.
*Beware that moving the referenced operator to a different location will break the references, and you'll have to manually update the `store_table` inside the component.*

## GlobalOutSelect

This component shows you your **Global OP Shortcuts** in a tree list view, as well as any `out` operators found in them.
Similarly to `op_store` you can drag and drop a row your network editor to place a **Select OP** if the row references an operator, as well as Open a viewer, Open parameters, Open a floating network at the referenced location.

#### Known Issues

- There might be a problem with refreshing the list when adding a new shortcut

## ExprHotStrings

[YouTube breakdown](https://www.youtube.com/watch?v=j43gZ0MB2xo)
Define `Abbreviations` in the first column that when used in a parameter expression will expand to the string defined in the `Expands` column.
Forget `absTime.seconds`, use `#AT`! The abbreviations work in-line too, meaing you can type `#AT * 0.2` or even combine them!

**IMPORTANT**: Due to what signals are available from TD API you have to have your mouse over the parameter box when finishing typing.

## midiMapper

Simple MIDI mapping tool by AlphaMoonbase.berlin. Drag and drop parameters onto the UI, learn, and move a fader/knob to assign. You can also modify the min/max range.
Right click on the folder tab to configure.

## oscMapper

Simple OSC mapping tool by AlphaMoonbase.berlin. Drag and drop parameters onto the UI, learn, and move a fader/knob to assign. You can also modify the min/max range.
Right click on the folder tab to configure.

## Olib Browser

Opens the [Olib Browser]() by AlphaMoonbase.berlin. You can browse and directly place tons of very useful components to your network.

## Open Templates

Opens a floating window of the current `Templates` container of the `OpTemplates` component. Right-Click to open custom parameters, Middle-Click to save.

## Perform Window Tools

Drag and drop an operator to set it as the `Window Operator` of the `/perform` Window. Left-Click to open the viewer, Right-Click to configure. In the configuration popup you have the option to turn NDI/Spout streaming of the same window on/off also.

Note: In case you want to change the perform window reference, do it so in the custom parameter of `/FunctionStore_tools/MY_TOOLBAR/containers/button_perform` and re-install the toolbar by pulsing the `Install` parameter of the `FNS_Toolbar` component.

## Global Mouse CHOP

A handy tool for quick testing of interaction. It has a lot of useful CHOP channels you can drag and drop from the popup.

## Global ResetPLS

[YouTube breakdown](https://youtu.be/G25n1DAI2pM)
This component takes care of all your reset needs, pulsing all 'resetpulse' or similar parameters of operators included in search.
You can enable or disable certain operator types (hope I didn't forget any). No more dragging a Keyboard In CHOP all across your networks!
You can also specify exceptions and whether those exceptions block further resets down the line (only relevant for COMPs).

It is bound to `Ctrl+0` hotkey (which I have bound to one of my mouse buttons as well).

### Conf

- Root: where opfindDAT should start the search
- Limit Depth: enable limit how far opfind should search
- Depth: Maximum depth of limit
- Except: List of opeartor exceptions the search should ignore.
- Exceptions Limit: only relevant for baseCOMP that are listed as Exception. If enabled all further operators under are also excluded. 
- Enable/Disable All OPtypes: sets the state of all operator type toggles
- Reset: Pulses reset parameter for all included operators


### TOP, CHOP, SOP, COMP

- Individual toggles enabling/disabling certain operator types (only ones relevant for resetting listed)
- For 'COMP' operators and 'Script TOP/CHOP/SOP/DAT': the component assumes a pulse parameter named 'Reset' or 'Resetpulse'. The list of assumed parameters can be edited under the 'Misc' parameter tab, clicking the Pulse 'Edit Custom Reset Pars'


### Misc

- Reset Timeline: if enabled resets root timeline to the frame specified in 'Reset Frame'
- Reset Frame: which frame to reset to if 'Reset Timeline' is enabled
- Custom Script: toggles executing a custom callback on reset
- Create Callbacks: create a text DAT next to this component where you can define an 'onReset' script
- Callbacks: Location of the callback script (points to the default script by default)
- Static Exceptions: you should list all pattern match strings here you want to exclude.
- A use-case for this is some common custom components such as the already present 'colour_lovers_picker'. You must prepend your string with a '^'.
- After adding more rows to this list you should re-save the component either as external tox or into your palette.
- Edit Custom Reset Pars: List of parameter names assumed to be present in 'Base', 'Container', 'Script TOP/CHOP/SOP/DAT's. You can add more rows.

## Swap OPs ***WIP!***

Swap selected operators. Simple! There are many edge-cases though and it's hard to cover them all, currently works pretty well with two operators (no COMPs yet though) and hitting the button, or the `Alt+Shift+S` hotkey. 

## Show/Hide Backdrops

The title says it all. Toogles this UI option for the currently selected pane. Can be useful when splitting panes and wanting to get rid of the backdrops quickly.

## Show/Hide Network Editor Grid

The title says it all. Toggles this UI option. Can be useful when working with particles, or just in general.

## Set Input/Viewer Smoothness

Sets the Input/Viewer Smoothness parameters found at the Common tab of selected TOP operators. Holding `Alt` while clicking an option from the dropdown will set it for all TOPs in your current network.

## Global Hog CHOP

Useful for quick stress-testing of your network. Opens the parameter window of a global Hog CHOP to be activated.

## Mute and Volume

Set the overall volume of TouchDesigner.

## CustomPar Tools

- Drag-and-Drop onto the icon:
  - A Parameter: Promote that Parameter to the Parent Custom Params and Bind/Reference automatically.
  - A COMP: Promote all Custom Parameters of the COMP to the Parent Custom Params and Bind/Reference automatically. 
- Left-Click: Opens **Parent Parameters**.
- Right-Click: Opens **Parent Component Editor**.
- Middle-Click: Promotes Parent Parameters further to its Parent.

---