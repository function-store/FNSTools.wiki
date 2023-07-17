## Hotkeys

- Ctrl+Alt+W: Opens **Parent Component Editor**.
- Ctrl+Alt+Q: Opens **Parent Parameters**.
- Ctrl+Shift+W: Opens **Selected COMP's Editor**.
- Ctrl+Shift+Q: Opens **Selected COMP's Parameters**.
- Ctrl+Shift+F: Palette Search 
  
## TD_SearchPalette

An awesome UI mod by [Yea Chen](https://github.com/yeataro/TD-SearchPalette) which adds a search bar to the Palette browser. I have added the hotkey `ctrl+shift+F` to focus the search bar and type right away.

## AltSelect

Quickly create `Select SOP/TOP/CHOP/DAT/COMP` of an operator by `Alt-Dragging` it to a new location in the same network viewer pane.

## AutoCombine

When holding `Alt` and placing a **Generator** type TOP (e.g. noise, circle, rectangle) this component sets the default `Combine with Input`, `Operation` as well as `RGB` (in case of Noise) parameters. The defaults can be set at the component parameters.

## AutoRes

When holding `Alt` and placing a **Generator** type TOP this component sets the `Output Resolution` parameter to `Custom Resolution` and the expression for the `resolutionh` (and similarly to `resolutionw`): `"tdu.tryExcept(lambda: parent.Project.width, op.AUTO_RES.par.Resolutionw)"`. This means if `parent.Project.width` is defined it will set the resolution to those values, if not it will set the resolution to the value defined by this component's custom parameters.
