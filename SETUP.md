# Initial Setup

Kommander has a number of options that must be set up the first time it is used. You should only need to perform these steps once.

To begin, launch Kommander

## Folder Setup

Users with a standard installation of Steam on their C: Drive will see an initial setup dialog that looks like the image below. 

![image](https://user-images.githubusercontent.com/44187035/216180319-49e09113-c478-439f-9a17-06974ee45ffb.png)

Kommander searches the registry for the Dayz entries in order to populate these fields. In most cases, the fields will populate automatically and will be correct. But it is possible for Kommander to get a folder location wrong. It is important that you check to make sure that the folder locations are correct for your system as Kommander will not work if these locations are incorrect. You can hit the "..." by each folder location to select the correct folder.

## Overview
* Mod Source Folder - The subfolder where you keep your source code.
* Packed Mod Folder - The subfolder where you keep the packed pbo of your mod.
* Archive Folder    - The subfolder where you keep the archive files for your mods.
* Game Folder       - This is where you have installed DayZ
* Server Folder     - This is the folder that you use for the server. Typically the SAME as the DayZ game folder.
* Profiles Folder   - This is your server profile folder which should be a subfolder of your server folder.
* Workbench Folder  - This is where workbench is installed.
* Source Data Folder - This is where you unpacked the DayZ game files. It is almost always P:\.
* Addons Folder      - This is the folder where you keep the addons for your mod. It is typically the !workshop folder.

## Details
### Server and Game Folders

Workbench requires that you use dayzdiag_x64.exe as both the server and the client.  Workbench's debugging features will not work unless you use the diag exe.  Dayzdiag_x64.exe resides in the DayZ game folder. Both the server and the game instances of dayzdiag_x64 must have access to the mods that you are developing and any additional mods that you need to include at launch.  For this reason, I recommend that you use the DayZ game folder as both your game folder and your server folder. The default is setup in this way.

![image](https://user-images.githubusercontent.com/44187035/216185059-ae8ea8a1-2545-4652-9784-f9dd0d1320d5.png)

If you have been developing using a separate server folder and want to switch to using the dayz foldder as the server folder, you will need to copy the mission folder, key folder, and the serverDZ.cfg from your server folder into the dayz game folder. However, if you **do not** make any special edits to these files Kommander can copies these for you. This is discussed at a later step below.

### Profile Folder

The profile folder is where the server will write the log files. It is also the location that mods will use to write server-side config and data files. 
As shown in green above, the profile folder must be a subfolder of the server folder. If you elect to make your server folder different from your game folder, you will need to change your profiles folder location also.

### Source Data Folder

The source data folder is almost always P:\.  It is the location where you unpacked the game data.  

![image](https://user-images.githubusercontent.com/44187035/216218270-f970c6ea-1b27-400d-901a-08ab35d21745.png)

This location must match the location set in workbench's options. 

### Mod Source & Packed Folders

Kommander expects your source code and packed pbo's to be kept in separate subfolders. You use the ... to create / select the appropriate folder.

![image](https://user-images.githubusercontent.com/44187035/216219491-c25a696a-9ac5-4894-81dd-9e422223ac59.png)

### Archive Folder

If you use the archiving feature, you must use the ... to create / select the appropriate folder.  This is where Kommander will save the zip files for your mods. The archives are organized into subfolders based on your mod's name.

![image](https://user-images.githubusercontent.com/44187035/216220189-337b5d3c-94c6-4978-ba36-694ab07e1f13.png)



