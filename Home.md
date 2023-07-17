# FunctionStore_tools

*by Daniel Molnar ([Function Store](https://linktr.ee/function.str) @function.str)* **Join my Discord**

---

This is a collection of **TouchDesigner** hacks and tools that can help you improve workflow as well as manipulate the default behavior of TD.
For example, with these tools you will be able to place operators with your preferred default parameters, operator chains, or even full render networks with one click; as well as swap operators, and more. 

The design principle of these tools is to be seamlessly integrated with the user experience of TD, meaning the learning curve and adaptibility of these tools should be easy for any level of TD users.

One main improvement area can be found at the bookmark toolbar. Upon installing additional icons will appear in the UI, giving you easy access to some of the main functions. However there are tools that work in the background and are accessible with simple shortcuts. 

Everything is documented here, so be sure to refer to this document and in general to my [TD Tips & Tricks & Hacks]() blog post. If something is still not clear write an issue here on github, or write me an e-mail or on discord.

Most of the tools are made by Function Store, with notable contributions from `AlphaMoonbase.berlin` and `Yea Chen`.  

While this tool is here for all the community to enjoy, I've spent countless hours on them so subscriptions and donations are welcome to keep the efforts alive!

## Installation

- Minimum TD version of the tool: TouchDesigner.2022.33910 (no guaranteess with older versions)
- Download the latest release `FunctionStore_tools.tox` from the releases sidebar
- Open a new project file
- Drag and drop the downloaded `.tox` to the root (`/`) level of your network
- Save the project file and set it as default startup file in `Preferences->General->Startup File Mode/Custom Startup File`
- Or just drag and drop the `.tox` to an existing project file's root level
- There might be errors shown initially but upon right clicking on the component and clicking `Clear (Children) Script Errors` they should be gone

---

## Table of Contents

---

## Acknowledgements

AlphaMoonbase.berlin with `Olib Browser`, `op_store`, `midiMapper`, `oscMapper` and lots of best practices I've learned from his components.
Yea Chen for the ever useful TD_SearchPalette.
Acrylicode and kim0slice for the early feedback and testing.
