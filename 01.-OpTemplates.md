# OpTemplates

Start with this feature as this is probably the most "innovative" and exciting addition to TD. 
This component lets you define default operator states which you may want to use instead of the factory ones, and is found under `FunctionStore_tools/OpTemplates` (or in the **Toolbar**)

## Template Definiton

The way you define and use default OP templates is very simple:
- Create a new `templates` container by clicking the custom parameter `Create Templates` --- you only need to do this once, or you can use the pre-defined one.
- Right-click an operator in the `OP Create Dialog` and click `Edit Templates...`
- *OR* manually create a **Base COMP** naming it the desired `OPType` attribute. E.g. for creating one for Trigger CHOP you would name it `triggerCHOP`
- Place your template operators of the same `OPType` inside this **Base COMP**.
- *You can define multiple templates for the same operator type!*
- *The name of the operator will show up in a menu when choosing from multiple to put down, so name away!*
- *You can chain additional operators after the template operator!*
- *You can also define whole Snippets (see next chapter)!*
- **It is strongly suggested that you bypass / disable cooking of template definitions to avoid performance issues or errors.**

#### Template Snippets

You can define OP snippets for an operator type which will behave the same way as other templates:
- Create a **Base COMP** inside the Base COMP named after the `OPType` described above.
- You can create any network inside this Base COMP that will be extracted when placing down a template, allowing you e.g. to summon a full render network with geo, camera, light (and whatever you want) instead of placing down only the Render TOP.
- *This is also the way to substitute an operator with a COMP if your heart desires!*

## Templates Usage

Creating an operator anywhere in your network using the `OP Create Dialog`, you will see a `>>>` mark show next to the operator type that you defined templates for.

1. Click the operator to start placing it.
2. Hold `ctrl+alt` when actually placing it in your network.
3. If there is only one template defined for the given OP type it will be replaced with the template automatically.
4. If there are multiple defined, you will see a menu pop up to choose which one you want to use (the name of the OP/COMP), and is then replaced.

You can simply place the templates, or insert them between connections, which also works with templates of OP chains and templates contained on Base COMPs. 


There are some assumptions when inserting however: 
- The operator with the same type and no inputs is taken as the first input of the chain
- The operator at the end of the chain is taken as the last output of the chain. 
- If there are multiple parallel "dead-end" operators it's more or less random what is chosen to be the output of the chain. This should not affect the majority of use-cases.

## Maintaining OpTemplates

It is strongly suggested that you externalize the your `templates` COMP containing your template definitions, so that all your projects moving forward will have the same templates always:
1. Right-click on your `templates` container and click `Save Compontent .tox` and save it to any location.
2. In the common page of `templates` parameters refer to this location by selecting the file in the dialog. It is best if it's an absolute path.
3. Save your default project file like this, and overwrite this external `.tox` whenever you add a new dialog.
4. You can click the `Save` parameter of the component to save the current state.

#### Known issues

- Creating an OP by typing the operator type fully and hitting enter will **not** give the opportunity to place a template instead.
- Relative operator references in parameters can be broken due to naming conflicts.
