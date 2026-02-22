# Extracting a model

For this example, we will export Furina from the game, so first we assume you have correctly made the CAB Map and Asset Map, so first do Maps > Open Asset Browser. Then in the freshly opened window, click on `Load AssetMap` and select the `.map` file created (the Asset Map). Wait for the assets to display and then we can begin doing our search. So characters in the game follow this naming pattern : `avatar_[body type]_[weapon type]_[name]` for for Furina it is `avatar_girl_sword_furina`, if you need any help finding this, look up on [this website](https://assets.escartem.moe) to find it.

In the name text box type the character name, and start the search.

> [!TIP]
> Every text box in the asset browser supports [regex](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Regular_expressions) to make your search easier

<img width="500" height="405" alt="image" src="https://github.com/user-attachments/assets/15326bac-9c14-4b04-bcd4-8f4db9fccdf2" />

Here we will just export the model, so we will remove the animations from the list. If you want to know how to export and use animations, [look at this video (very outdated)](https://ua4e.escartem.moe/hk4e/files/20230923_041711.mp4). So to remove them, we click on `Select Types` and uncheck `AnimationClip` and search again. Then we can select all elements in the result because there aren't too many left and click on `Load Selected` and wait for the load to finish, it may take a few minutes.

<img width="500" height="311" alt="image" src="https://github.com/user-attachments/assets/62900c1a-4b37-4353-acb4-8fd479cbc71f" />

In here, since the character is a `GameObject`, we will search directly in this tab for the same string; this box also supports regex. Then we need to press enter until we find exactly the character. You may have many elements with similar names, but it must exactly be `avatar_girl_sword_furina` (for npc or monster, the closest not identical)

<img width="500" height="740" alt="image" src="https://github.com/user-attachments/assets/ee079cbd-980d-4bd0-8563-aae9a1454cba" />

Select the node (not the CAB one or the second Furina one inside) and then click on Export > Models section > Export Selected. Wait a bit and you should have a `GameObject` folder created with the character inside.

<img width="500" height="173" alt="image" src="https://github.com/user-attachments/assets/9392715f-a4ca-43a8-8337-43763f0c39d4" />

Then you can import the `.fbx` into Blender, for example, and if you do so, you may notice something looks wrong :

<img width="500" height="362" alt="image" src="https://github.com/user-attachments/assets/3a589e8b-8f17-4f0a-a02b-8c8d9fbc504c" />

In order to fix that, we will go on the `Shading` tab, click on the character body (not the black lines) and you should see her material.

<img width="500" height="405" alt="image" src="https://github.com/user-attachments/assets/bb3c9792-3197-4c62-9d6c-5953cf2feaa6" />

Then, for every material in the list, you can disconnect the alpha input on the Principled BDSF node. If you need any help on this step, please look at [Blender documentation](https://docs.blender.org/).

After doing so, if you still have incorrect looking parts like so :

<img width="500" height="400" alt="image" src="https://bin.escartem.moe/2026/02/22/oydVMxszVe.png" />

Select the material of the part that doesn't look correct and set the Alpha value of the texture node to `None`

<img width="500" height="439" alt="image" src="https://github.com/user-attachments/assets/751d7966-f903-4f6e-9f93-d662a93a8590" />

This looks better! For the final touches, we can hide the colliders (black line) and the effect meshes (white part on her dress) and the eye effects (stars in her eye)

<img width="500" height="994" alt="image" src="https://github.com/user-attachments/assets/ecae9395-88fe-4f07-856d-e37b7c76247d" />

And this is done! For the next parts, animating, posing, shading, etc. you should look at the respective tools documentations.


***


# [🔥 You can now look at the second example to see more stuff you can do with Studio](https://github.com/Escartem/AnimeStudio/wiki/Example-2-%E2%80%90-Extracting-a-GCG-card)