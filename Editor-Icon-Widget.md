### Editor Icon Widget

When making Editor Utility Widgets and tools, it is a pain to create your own icons for simple stuff the engine already has. This tool solves that. It is simily a widget that shows a list of all available slate brushes from select folders and provides them for use exactly as UImage.

![Animated image showing an overview of the features of the Editor Icon Widget.](https://github.com/Ryan-DowlingSoka/RedTechArtTools/blob/main/Documentation/Images/eiw.overview.gif)

The lists of folders is configurable, so if you like working with SVGs you can also add your own folders to the list, and they will be populated. Paths are relative to the /Engine folder. Project paths are untested but probably are accessible by using ../ at the start to get out of the Engine folder.

![Image showing Project Settings > RED Tech Art Tools > Editor Icon Widget Search Paths](https://github.com/Ryan-DowlingSoka/RedTechArtTools/blob/main/Documentation/Images/eiw.configurations_list.png)

The widget is editor only, use in a runtime widget will fail to cook.