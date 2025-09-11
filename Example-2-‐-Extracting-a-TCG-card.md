# Extracting a TCG Card

For this second example, we will see how to export a Genshin TCG card and the animations for Klee's card. We will not explain all the elements already seen before to focus on the new subjects seen here. And while a TCG card is very specific it is again a way to present a lot of situations you may face even in others games.

So unlike before, we will need to rebuild the AssetMap but a different version, to do go to Options > Export Options, and uncheck `Minimal AssetMap`

<img width="550" height="486" alt="image" src="https://github.com/user-attachments/assets/9e9be5dc-75a9-4233-817a-04264c33cbfa" />

Then rebuild the map only.

> [!WARNING]
> It is recommended that you build it in a `MessagePack` format (not JSON or XML as it may be GB in size!) and that you also don't overwrite your previous map too, this map is for special assets that cannot be seen by default. You usually won't need but in this case, we will, so you should save it as a second file like `genshin map full.map`
> You should also check the setting again once it is done so you don't forget, non-minimal asset maps are way bigger than normal one and way slower to navigate through in the AssetBrowser

Once done, we load the map as usual and search for `gcg_cardface_char_avatar_[character name]` and we load all the assets, there shouldn't be many, once done we head over to the `Asset list` tab.

> [!TIP]
> Some characters have a different internal name. To find it, you can use [this site](https://assets.escartem.moe) as a reference, go to the Avatar folder and search here

<img width="2229" height="1292" alt="image" src="https://github.com/user-attachments/assets/9e40656c-c41d-4870-8723-85cb6fc888a1" />

In here we will look for 3 specific assets :

| Name | Type |
| - | - |
| `Gcg_CardFace_Char_Avatar_Klee_Spine` | `Texture2D` |
| `Gcg_CardFace_Char_Avatar_Klee_Spine.skel` | `TextAsset` |
| `Gcg_CardFace_Char_Avatar_Klee_Spine_Atlas` | `MonoBehavior` |

> [!INFO]
> The non-minimal asset map we built allows us to acquire the `MonoBehavior` asset that we need, the others can be seen using a normal asset map

So first, we will select both the Texture and the Text asset only, and export them using Export > Selected assets.

> [!INFO]
> Text assets, as the name indicates, contain text, but they are usually used for storing binary files that do not fall in the usual Unity types. For example, here the asset name ends with .skel, and the text data is gibberish; that's because it's the literal data of the .skel file. You can easily notice that if a text asset ends with an extension, otherwise it may actually be text (some file formats are also text, like .json that you may 
encounter)