# Settings

Now that you have Studio ready and running, it's time to configure it ! In the following examples, I'll use Genshin, but the same principles apply to the other games. First, we need to set the game. To do this, we will click on Options > Select Game. Then in the pop-up, game type is `Hoyo game`, game is the one you need, and for the version, `Live` means the latest version; the other options are for early builds of the game.

<img width="500" height="267" alt="image" src="https://github.com/user-attachments/assets/a1add93d-20c7-4713-820e-c72f76331a8c" />

The second setting that you have to change is the scale factor of models; you can edit it in Options > Export options. The default value is `1`, set it to `100` :

<img width="500" height="441" alt="image" src="https://github.com/user-attachments/assets/41769013-4801-47a1-b325-373b67aec27d" />

These options are automatically saved, so you don't need to redo this each time.

To save time, you should build the maps by selecting the Blocks folder of your game, not the base one that has the .exe, you can find them there :
- `GenshinImpact_Data/StreamingAssets/AssetBundles/blocks`
- `StarRail_Data/StreamingAssets/Asb/Windows`
- `ZenlessZoneZero_Data/StreamingAssets/Blocks`


***


# Building the Maps

The second step of the process is building 2 map files, the `Asset Map` and `CAB Map`.

> [!TIP]
> The maps that you generate are files stored on your computer, and you do not need to rebuild them every time you work with the game; just reload them each time. The only time you need to remake them is if the game gets updated.

## Asset Map

Because it is not possible to load the entire game at once, but you may still wanna get specific assets, we create this file, which contains the list of every single asset in the game and where it is stored in the game, so you can browse them without having the game loaded.

To build this one only, you can do Maps > Asset Map section > Build. Then in the first popup select output folder and map name, and in the second popup the game installation directory.

To build both Asset Map and CAB Map, continue reading.

## CAB Map

Some assets have dependencies on other assets. To prevent having to fix the dependencies manually, we build this map that, when loaded, every time you try to load assets, it will automatically find the dependencies of those and load them as well.

To build this one only, you can do Maps > CAB Map section > Type a name in the text box > Build > Select game folder

To build both Asset Map and CAB Map, you can do Maps > Build both section > Type a name in the text box > Build

Once they are done, you need to load the CAB Map by selecting it in the list (Maps > CAB Map section > Load)

The CAB map does not resolve dependencies only known at runtime (e.g. how ZZZ avatar meshes are stored separate from the corresponding `Animator` objects), so it may still be required to manually ensure those objects are loaded.


***


# ZZZ Special Case

If you intend on extracting models or animations from ZZZ, we encourage you using the [acl branch](https://github.com/Escartem/AnimeStudio/tree/feat/acl_fix), you will need to build the tool yourself here (or ask in the discord for a build) but this version will work better for this (though not entirely ! if some animations or models are broken no need to file a report, we are aware of it and that's why it's a work in progress branch)


***


# [🎴 Now that you have finished configuring Studio, you can start looking at 2 examples to get the flow of extracting assets work](https://github.com/Escartem/AnimeStudio/wiki/Examples)