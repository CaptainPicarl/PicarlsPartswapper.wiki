Welcome to the PicarlsPartswapper wiki!

# Introduction
PartSwapper is a tool that shares a category with SEToolbox and all the other blueprint editors out there. That said: This one is mine, and I've gone through a good amount of trouble to slap a baja blast-flavored GUI on it since I know you folk like buttons and stuff.

I'd appreciate it if you wrote issues here on Github and spared my DM's.
Don't get me wrong - I'll answer where I can, but if the issue seems to have any kind of depth: Spare us both, and write the issue here on Github.

I'm sharing this tool because I have enjoyed Space Engineers greatly over the years, and this is my effort to minimize the time folk spend in creative on their servers while upgrading ships - so they can spend more time playing in survival. We have all been fortunate to have a great modding community that has kept this game going: so I consider this a sort of public service in-kind on my behalf. 

I hope this tool can help any of you on servers with tiered tech spend less time hunting blocks in your grids, and more time flying!

# Open Source?
"You should open source this! Get help on it! Collaborate!" I've had said to me...
However:
  - Partswapper's TUI version was once open sourced!
    - Collaborators never stepped forward.
    - The folk who might have been collaborators were kinda creeps.
    - Working with random folks on the internet would take more bandwidth and headspace to manage than I'd like to deal with right now.
      - I prefer keeping this as my 'garage project' that I improve occasionally, release to you folk, but ultimately retain control of.

# Installation
- Partswapper is only supported on Windows OS

Just run the program out of the unzipped Partswapper directory on a Windows machine, and it should *just go*.
Write an issue if not!
# Known issues
- The interface is ugly
  - I know.
- There's a bunch of controls that do nothing / do something poorly / seem vestigial from development!
  - Yeah, that's gonna happen. I'm prioritizing getting cool features-and-functions out the door over polish.
- Something is broken! Ahhhh!
  - Keep calm and write an issue. It's free. Just a Github account and clicking the 'Issues' tab above, then follow the 'New Issue' prompt.

# Functionality
The following are explanations-via-demonstration of the major functions of Picarl's Partswapper.
These screenshots will likely look a little different as versions progress, but I'll try to keep these updated.

## GridRenderer - WIP/Broken
View a slice-by-slice image of your ship!

https://github.com/CaptainPicarl/PicarlsPartswapper/assets/109193553/b674694a-2391-44b3-bc30-745404c21cb4

(Hopefully, someday, an editing surface. Right now - just an ugly toy. Here's an example of a 'slice' of a Star Trek Federation grid.)


## PartSwapper
The main bread-and-butter of Partswapper: Partswappin'!

![image](https://github.com/CaptainPicarl/PicarlsPartswapper/assets/109193553/be5b0edf-44c4-435d-b44a-cfb2bf878410)

Usage: Select the part on your ship you want to replace from the "Parts on your ship" listbox.
Next: Select the part that you want to replace the original part with, either using the 'manual' mode and selecting a part via partcategory-and-partname, or by switching to the 'similar blocks' tab: which will attempt to locate blocks similar to the block you have currently selected.

### Manual Mode:
![image](https://github.com/CaptainPicarl/PicarlsPartswapper/assets/109193553/590ddc8c-56f9-4221-a834-223f3aa4aeda)

### Similar Blocks Mode:
![image](https://github.com/CaptainPicarl/PicarlsPartswapper/assets/109193553/ea900128-48fd-4efe-9e8c-efc59bdff4b2)

#### Example: Swapping o2h2 tanks with manual mode
Manually swapping T1 o2h2 tanks for t2 (Click 'Swap Parts' to perform the swap):
![image](https://github.com/CaptainPicarl/PicarlsPartswapper/assets/109193553/1252a2d7-ecbf-4c6f-b8b2-ead8346f363a)

Once I click 'Swap Parts' (after the above image, where I made my selection), Partswapper tells me how many parts were replaced:
![image](https://github.com/CaptainPicarl/PicarlsPartswapper/assets/109193553/2fa1d3f8-ab08-4e67-ac8e-fcbcf314ac0a)

I can then see the transaction in the transactions tab:
![image](https://github.com/CaptainPicarl/PicarlsPartswapper/assets/109193553/7e3cb160-fdc4-4f91-8fa2-c5858cfcef3e)

### AutoTech
Auto-Tech will allow you to input a tech level (Currently only 0-3 supported), select which major category of blocks you want to upgrade, and the Auto-Tech tool will attempt to change every block definition to the selected tech level.
![image](https://github.com/CaptainPicarl/PicarlsPartswapper/assets/109193553/52fc7011-8da1-4f91-a650-a80e772005c0)

### STC Auto-Trit Armor
There's nothing flashy to this tool, but it does what it says:
If you play on the Star Trek: The Continuum server, but you have a design that is made of normal armor and you want to convert all of that to Tritanium armor automatically - this tool will iterate through every armor block, determine its tritanium variant, and attempt to replace.

![image](https://github.com/CaptainPicarl/PicarlsPartswapper/assets/109193553/cc40e166-5812-431c-b97b-58efff5326aa)

### Remove Blocks Except
This tool will iterate through all the blocks in your ship, and if that 
![image](https://github.com/CaptainPicarl/PicarlsPartswapper/assets/109193553/d3741d59-7128-4813-b7c6-2546b02275bc)

### Remove Specific Blocks
This tool will iterate through all the blocks in your ship, and if that block variant name contains the term you provided: It will be deleted.
![image](https://github.com/CaptainPicarl/PicarlsPartswapper/assets/109193553/bb15d9aa-512a-452d-a6b6-31b779dc26c5)

### Remove Armor
Depending on which radio button you choose (All Armor / Heavy Armor Only): this tool will remove all armor from your ship.

![image](https://github.com/CaptainPicarl/PicarlsPartswapper/assets/109193553/02ec9cdc-d569-4c0b-95a6-5c89a312db59)


### Auto-Backup
Every time you perform an operation with Partswapper: It will attempt to make a backup of your grid.
You can find these backups, dynamically-named with timestamp, in the blueprint folder of the grid you were trying to modify:
![image](https://github.com/CaptainPicarl/PicarlsPartswapper/assets/109193553/f106f12f-b45b-4831-bad8-e2638afd45a4)

### Auto SBC5 Deletion
Every time you perform an operation with Partswapper: It will attempt to remove the existing SBC5 (compiled SBC) of the grid you are working on.
This allows you to simply make changes, alt-tab back into game, and re-paste your grid to see the changes immediately!
Simply remove everything in the name besides "bp" (if you have file extensions turned off), or otherwise just correct the sbc filename to match 'bp.sbc' - and you will have recovered that file to the previously-named timestamp!

Disclaimer: I am not responsible for busted block orientations. Go yell at your local modmaker for that.

## Weaponcore Stats - WIP/Broken
Probably the next-biggest feature in the pack: Partswapper iterates through all of your mod folders, compiles the weaponcore data definitions, and plots their definition values (pre-overrides) into a graphing engine.


Currently - There's only one stats window that appears, it's ugly, and the colors are whack. I know all of that.
The underlying parser is still being written, and modeling takes some time. That said - it's coming along!

![image](https://github.com/CaptainPicarl/PicarlsPartswapper/assets/109193553/e50ef4e7-c9a4-4d08-b005-5c498826560a)

#Known Issues
- 14JUN2024: If you blow past the prompt to setup your SE Dir or ModsDir - You're gonna throw Exceptions later. 
- 14JUN2024: Some blueprint filenames / paths may have issues if you have crazy characters in there. If you find errors in the event logs about the XML Viewer failing to load: Try changing blueprint names/paths to something a little less complicated.
