# PartSwapper 2024

PartSwapper 2024 was an attempt to bring a fresh GUI to PartSwapper that allows users to get a better idea of what changes PartSwapper will actually make to their grids.

As with the original PartSwapper: This is a 'garage project'. The features will likely work better in the backend than they look on the frontend. Some features likely have bugs and crashes that I haven't found. 

**Please file issues for these and refrain from DMing me on Discord.**

(That's not to say: "Dont talk to me", but I want to remove any expectation that I will drop what I'm doing as soon as you find a bug and work on it then and there. I work at my own pace, by my own prioritization. Notifiying me that you submitted a ticket is fine, and I may reach out to you afterwards - but you get what you pay for here. And you paid...nothing! HA!)

Anyways, introducing PartSwapper 2024...

![image](https://github.com/user-attachments/assets/e52409b0-81ad-4fa7-ad54-7e20f920a92a)

## New Features...
* GridRenderer - a "slice-by-slice" rendering of your grid.
![image](https://github.com/user-attachments/assets/06b2cad2-7648-4ced-83fc-0c1e9ff897e7)

* Tabs! Specifically: A tab for each subgrid in the blueprint! Just note: Single-block grids will look funny. Here's a piston head:
![image](https://github.com/user-attachments/assets/24f625ab-789e-4ebd-a2b5-44f03b77d3a0)

* CubeBlock Definition Settings - Multiple definitions of the same block? No problem - just choose which one, and your grid stats will adjust accordingly!
![image](https://github.com/user-attachments/assets/9661b90a-dab5-4a39-8bf0-05338a621f49)

* GridStats - a per-component-category breakdown of the blocks on your grid and their PCU allocations
![image](https://github.com/user-attachments/assets/a5a14d37-e90f-4923-91e0-400990065128)

![image](https://github.com/user-attachments/assets/eac1d25f-8a02-4c08-835d-6c36fb6d635e)

![image](https://github.com/user-attachments/assets/cabc156d-0b56-4b62-b30f-525a3ee89411)

![image](https://github.com/user-attachments/assets/9e595acf-7426-42aa-8a9b-c4f3cffdd359)

## Improved Features...
* PartSwap Operation - Now iterates through all your workshop mod files and provides the blocks it finds as options for you to swap existing parts. Also added a primitive search function (contains-based) for filtering existing parts on your grid, as well as parts detected on your disk. (Yeah - it's ugly, but it works.)

![image](https://github.com/user-attachments/assets/8bafe9e6-c0f6-49d4-8ad0-45745598f8b4)

* Remove Tool - Remove Armor, Non-Armor, or specific blocks, or an 'EXCEPT' mode!

![image](https://github.com/user-attachments/assets/649f36c8-43d9-4d01-8e30-ead41210c274)

## Older Features
* AutoTech - Automatically 'upgrade' or 'downgrade' parts based off predictable naming schemes. Specifically: 2x/4x/8x schemes. (POTENTIALLY UNSTABLE!). To use: Select a tech level and a part category: and it will detect and 2x/4x/8x and replace with the appropriate 2x/4x/8x you specify.

* SBC Backup - SBCs are automatically backed-up in your blueprint directory after each transaction. Before a transaction occurs: Your original blueprint is saved with a timestamp. Example:

![image](https://github.com/user-attachments/assets/e94dd0e4-a2c4-4ebc-bdf1-ee052ba54d72)

## Installation and Usage...
This package should be entirely self-contained and posses all the libraries needed to run. That said: So many of you are going to blow past the initial prompts to find your SE directory and Workshop directory - so let me put this in bold font...

**DONT IGNORE THE PROMPTS**

One of you dorks is going to ignore the prompts, and this document. DM me saying 'It's brrrrroooooke!'. So here's how to 'Reset' PartSwapper in case you mess that up.

PartSwapper retains a JSON-formatted settings file in your %appdata%/Roaming/PicarlsPartswapper directory. The file itself is "Settings.JSON".

Delete that file to 'reset' PartSwapper - and you should get the prompt to point Partswapper at the appropriate directories again.

### Known Broken / WIP / Not Intended For Users
* DebugMode - It's more for me than for you. It'll draw funny lines on the grid, though, so maybe you're into that? Either way: It's going to slow down processing. I don't recommend ever using this. (Not Intended For Users)
* TransparentRenderer - This thing has been a pain in my butt. I'll get it working eventually. For now: It does nothing. (WIP)
* Image Manipulation - Yeah: You can't, at this time, manipulate the orientation of the rendering grid. It's not a priority, but it's a (WIP).

### FacistFee
No, I will not remove my political splash intro screen.
What can you do about it? Nothing. Better yet: Stop using the program. 
If your snowflake sensibilities are offended by that message - I don't want to help you anyways.
This world is political. This software is mine. You have no say in it. 
