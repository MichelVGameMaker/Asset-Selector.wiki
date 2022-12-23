# G2L_Asset_Selector

Assets selection widget for imguigml allowing to scan existing assets (object, sprite, audio, shader…), display them in a sortable list and allow user to pick one.


## About

### Use case
I built a simple user interface on top of Evoleo’s LDtk parser. https://github.com/evolutionleo/LDtkParser
In the process, I included a Selector feature that would allow the user to choose an object, a level or a tileset from Game Maker project to define conversion mappings between LDtk and Game Maker (mappings dictate rules like ‘this LDtk entity should convert to that Game Maker object’…). The list would scan all assets existing in the currently running project to prevent any error in defining mappings. My code became quite hard to follow so I decided to package this in an imguigml widget, to extend its features (adding sorting and filtering options) and to share it with whoever is interested.
 

### Features
Asset_Selector is quite straightforward. Each selector is created to target a specific asset_type (object by default).
From there, it will display the list of all the assets associated to that type. Clicking an asset in the list will return an array with three values “à la” imguigml. The first one is a Boolean that will be true when user clicks an item in the list. The second is the asset_index associated to the clicked item. The third one is the asset_name.

Above the list, two buttons [Az] and [Za] allow to sort the list alphabeticaly (ascending and descending) and an input field allows to filter the list on items containing the specified string (case INsensitive).
Due to the memory limit of imguigml_list_box(), the list is split in pages of 100 items. You can navigate with [0] [1] [x] wich will bring you to the associated page. The number of items per page is defined by the G2L_ITEMS_PER_PAGE #macro.

If you have enabled this option when creating the Selector, a combo box will be displayed below the list to allow the user to change the asset_type, which will rescan the assets accordingly.
Asset_Selector supports : object, sprite, audio, shader, tileset, room, animcurve, sequence. All of them are scanned in the running project, except for layer that will scan layers in the current room. Scripts are listed but for now just scan Game Maker native function.


### License
G2L Asset Selector is fully free. Do whatever you want with it.
 

### Version and Platform
G2L Asset Selector is tested on Game Maker LTS and on windows platform.


## Installation
G2L Asset Selector is just one class.
If you already have imguigml in your project, you can just copy the code for this class from G2L_Asset_Selector script and paste it into any script of your project.
If you need to import both imguigml and G2L_Asset_Window, you can import the bundle as a local package in your Game Maker project.
- Download the .yymp file from GITHUB.
- Import it inside your project. You can do this by dragging the *. yymp file from an explorer window onto the GameMaker IDEor by clicking "Import Local Package" within the Tools Menu. In both case, a window will pop up to define import parameters. Click “add all” and “OK”. 
- This will create three items in your Asset Browser: imguigml folder (“IMGUIGML BY ROUSR”), a script ("G2L_Asset_Selector"), a readme note ("G2L_Asset_Selector_ReadMe"). This will also include an external font file ("04b24.TTF"). Do not forget the font as included file. 

### How to use
Create a struct of the Asset Selector class, the first argument defines the asset type (using asset_xx constant from Game Maker), the second argument, when set to true, allows user to change the asset type anytime.
Call the imguigml_step() method for this struct (exactly like you would do when calling imguigml_combo() or imguigml_list_box())
This method will return an array [change, index, name]
- change: true/false, true when an item is selected in the list
- index : asset_index of the selected item
- name : asset_name of the selected item

You can then use this in your code for example to play the associated sound, set an instance’s sprite to the associated asset, navigate to a specific room…

Please remember; Asset Selector requires imguigml and imguigml_step() needs to be called within your imguigml instructions.
 
Example:
>// Create event:
>
>my_window = new G2L_Asset_Window();
>
>//  Imguigml instructions – in the step event of your code
>
>Var _ret = my_window.imguigml_step()
>
>If _ret[0] show_debug_message(“You clicked asset with index “ + string(_ret[1]));