### Overview
KiCad is a very powerful open-source ECAD software created to help you design schematics and PCBs. It is a frustrating software to learn at times, but is very useful once you get over the hump.




### Importing Symbols/Footprints/3D Models
This is annoying, no way around it. Heres how I do it, feel free to edit this if you've found a better way. This is for KiCad 9. Steps 1,2 only have to be done once. Rest need to be done each time you import.

1. Create a main KiCad folder/directory somewhere, I have a directory of git repos on my machine already, so I put it there and track my directory with a git repo (public on my profile). Put yours wherever you want, I like to have mine on my GitHub for sharing.
2. Create subfolders for: symbols, footprints, 3d-models
3. Download the Schematic + Footprint + 3D Model from Snapmagic/Ultralibrarian (Sometimes one has it and the other doesn't, google part number and "ECAD" after it to find what you need)
4. Extract/Unzip (Windows Only)
5. Place .kicad_sym and .kicad_mod into the directories you made in step 2
   5.1. If you have a 3d model, drag the .step file into the directory you made in step 2.
6. Open Symbol Editor
7. Navigate: File -> New Library -> Global
8. Name your library (This can be a single part library or a collection, say of capacitors that are not on KiCad)
9. Search the name of the library you made on the left panel of Symbol Editor, click on it
10. Navigate to File -> Import -> Symbol (You can also make your own but that sucks)
11. Navigate to your downloads folder and click through the folder you just downloaded until you can import the _**.kicad_sym**_ file, this is your symbol.
12. Reminder that KiCad **DOES NOT AUTOSAVE**, save often, none of these changes will stick otherwise.
13. Keep Symbol Editor open, open Footprint editor and navigate to your custom footprint directory that you just made in step 2. Highlight it.
14. Repeat the steps to import from the downloaded folder. You are looking for a **_.kicad_mod_** file this time. import and save.
16. (if you have 3d model) Open your new footprint and go to 3d model tab, click the folder icon, navigate to 3d model folder, select .step file. adjust the model as needed to fit the footprint. click ok and save the footprint editor.
17. Go back to Symbol Editor, click on the symbol, press 'E' (Hotkey for Properties menu). Click Footprint and and the little icon "||\" on the right and link it to **the footprint you imported NOT the footprint you downloaded** (if you do that, when you delete the download you lose the symbol and library)
18. Save and close.
19. You can delete the downloaded folder now to save up on clutter and space.

Super Easy, right? 

Learn More about this topic: [here](https://forum.kicad.info/t/kicad-7-8-9-beginners-guide-to-personal-symbol-and-footprint-libraries/38738)



### Useful Resources
* Phils Lab on Youtube