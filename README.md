## Attack on Teufort DLC
This is the optional content pack for the Attack on Teufort gamemode. You can play without it. With it you see the custom robot icons and hear the custom sounds of servers that use them. The missions that come with AOT use none of them.

### What is in it
---
| Folder | What it is | Size |
| --- | --- | --- |
| `materials` and `sound` | The robot icons and the sounds | 86 MB |
| `maps` | 43 community maps, each with its navigation mesh, the road map the robots walk by | 2.1 GB |
| `navs` | More navigation meshes, for server owners. TF2 does not read this folder: a server needs `<map>.nav` in its `maps` folder. AOT makes a missing mesh itself, so most servers need none of them | 290 MB |

The two GitHub ways below download all of it, about 2.4 GB once unpacked. The Google Drive way is a 77 MB zip with the icons and sounds only, as they were on 21 June 2020.

### Installation
---

#### Tutorial: How to find your `tf/custom` folder
If you already know how to do this, skip ahead.
1. Go to your Steam library and right click on Team Fortress 2.
2. Click properties and a small window will appear.
3. Go to the `Local Files` tab.
4. Click `Browse Local Files`.

#### Manual via GitHub #1
1. Download [GitHub Desktop](https://desktop.github.com/) and install it.
2. Launch GitHub Desktop.
3. Press `CTRL + SHIFT + O`.
4. You will see 3 tabs (GitHub.com, GitHub Enterprise Server and URL). Click on `URL`.
5. Enter `AttackOnTeufort/AOT-DLC` under the first "Repository URL or GitHub username and repository" entry.
6. Find your tf/custom folder location and place it in the second entry below. For example, the standard Team Fortress 2 installation on a 64 bit OS under the C drive looks like this: `C:\Program Files (x86)\Steam\steamapps\common\Team Fortress 2\tf\custom`
7. Make sure the entry ends with a new folder name such as `AOT DLC`. For example, `C:\Program Files (x86)\Steam\steamapps\common\Team Fortress 2\tf\custom\AOT DLC` so that it will install into a new folder within tf/custom. Mods will not work when they are solely placed into the tf/custom folder!
8. Click on `Clone` and the content will start downloading.

#### Manual via GitHub #2
1. Click [here](https://github.com/AttackOnTeufort/AOT-DLC/archive/master.zip) to download the whole pack from this repository.
2. Find your tf/custom folder location. For example, the standard Team Fortress 2 installation on a 64 bit OS under the C drive looks like this: `C:\Program Files (x86)\Steam\steamapps\common\Team Fortress 2\tf\custom`
3. Create a folder inside your tf/custom folder named `AOT DLC`.
4. Open the zip file, then the `AOT-DLC-master` folder in it, and extract what is inside that folder into `AOT DLC`. `AOT DLC` must then hold the `materials` and `sound` folders themselves.

#### Manual via Google Drive
1. Click [here](https://drive.google.com/file/d/1aXBCLmij9WkD9DyOxvhRJlCA4Lt5xJpf/view) to download the icons and sounds via Google Drive (77 MB, from 21 June 2020). It has no maps, misses the three countdown sounds, and its giant Demopan icon shows no picture. For those, use one of the GitHub ways.
2. Find your tf/custom folder location. For example, the standard Team Fortress 2 installation on a 64 bit OS under the C drive looks like this: `C:\Program Files (x86)\Steam\steamapps\common\Team Fortress 2\tf\custom`
3. Create a folder inside your tf/custom folder named `AOT DLC`.
4. Extract the contents of the zip file into the newly created `AOT DLC` folder.

### Updating
---
When there is an update to the content pack, this repository will update.

#### Manual via GitHub #1
1. Launch GitHub Desktop.
2. Under the "Current Repository" option at the top left of the interface, make sure it is set to `AOT-DLC`. If it is not, click on it and change to the DLC repository.
3. You will see "Fetch Origin" or "Pull Origin" 2 options to the right of Step 2.
4. If it says "Fetch Origin", click on it and it should show "Pull Origin" if there is an update.
5. If it already says "Pull Origin", click on it and it will start updating.

#### Manual via GitHub #2
1. Click [here](https://github.com/AttackOnTeufort/AOT-DLC/archive/master.zip) to download the whole pack from this repository.
2. Find your tf/custom folder location. For example, the standard Team Fortress 2 installation on a 64 bit OS under the C drive looks like this: `C:\Program Files (x86)\Steam\steamapps\common\Team Fortress 2\tf\custom`
3. Open the `AOT DLC` folder inside your tf/custom folder.
4. Open the zip file, then the `AOT-DLC-master` folder in it, and extract what is inside that folder into it, over the old files. `AOT DLC` must then hold the `materials` and `sound` folders themselves.

#### Manual via Google Drive
That zip does not change. To get newer files, delete your `AOT DLC` folder and install the pack again in one of the GitHub ways.

## Troubleshooting
There may be some issues with your installation preventing you from seeing and hearing the custom content.

#### Simple Solution
Type ```snd_restart``` into your Team Fortress 2 developer console.

#### Guaranteed Solution
If the first method didn't work, try the following.
1. Close Team Fortress 2.
2. Go to ```C:/Program Files (x86)/Steam/steamapps/common/Team Fortress 2/tf/custom/AOT DLC/sound``` (may or may not have (x86) depending on your computer).
3. Delete the file named ```sound.cache```. It is TF2's own list of the sounds in that folder, and TF2 writes a new one.
4. Go back to the ```tf/``` folder and do the same in ```sound``` and in ```download/sound```.
5. Boot up Team Fortress 2.
6. If you still cannot hear it, type ```snd_restart``` into your Team Fortress 2 developer console.
