# Extracting a GCG Card

For this second example, we will see how to export a Genshin GCG card and the animations for Klee's card. We will not explain all the elements already seen before to focus on the new subjects seen here. And while a GCG card is very specific it is again a way to present a lot of situations you may face even in others games.

So unlike before, we will need to rebuild the AssetMap but a different version, to do go to Options > Export Options, and uncheck `Minimal AssetMap`

<img width="500" height="441" alt="image" src="https://github.com/user-attachments/assets/9e9be5dc-75a9-4233-817a-04264c33cbfa" />

Then rebuild the map only.

> [!WARNING]
> It is recommended that you build it in a `MessagePack` format (not JSON or XML as it may be GB in size!) and that you also don't overwrite your previous map too, this map is for special assets that cannot be seen by default. You usually won't need but in this case, we will, so you should save it as a second file like `genshin map full.map`
> You should also check the setting again once it is done so you don't forget, non-minimal asset maps are way bigger than normal one and way slower to navigate through in the AssetBrowser

Once done, we load the map as usual and search for `gcg_cardface_char_avatar_[character name]` and we load all the assets, there shouldn't be many, once done we head over to the `Asset list` tab.

> [!TIP]
> Some characters have a different internal name. To find it, you can use [this site](https://assets.escartem.moe) as a reference, go to the Avatar folder and search here

<img width="500" height="289" alt="image" src="https://github.com/user-attachments/assets/9e40656c-c41d-4870-8723-85cb6fc888a1" />

In here we will look for 3 specific assets :

| Name | Type |
| - | - |
| `Gcg_CardFace_Char_Avatar_Klee_Spine` | `Texture2D` |
| `Gcg_CardFace_Char_Avatar_Klee_Spine.skel` | `TextAsset` |
| `Gcg_CardFace_Char_Avatar_Klee_Spine_Atlas` | `MonoBehavior` |

> [!NOTE]
> The non-minimal asset map we built allows us to acquire the `MonoBehavior` asset that we need, the others can be seen using a normal asset map

So first, we will select both the Texture and the Text asset only, and export them using Export > Selected assets.

> [!NOTE]
> Text assets, as the name indicates, contain text, but they are usually used for storing binary files that do not fall in the usual Unity types. For example, here the asset name ends with .skel, and the text data is gibberish; that's because it's the literal data of the .skel file. You can easily notice that if a text asset ends with an extension, otherwise it may actually be text (some file formats are also text, like .json that you may 
encounter)

Once they are extracted, we will select the third asset, the tool may give you a pop-up asking you to select a file, for hoyo games and a lot of encrypted ones, that file is not easily obtainable, and in the context of this extraction, we don't need it anyway, so you can just dismiss it. Then extract the asset using Export > Raw > Selected assets.

<img width="500" height="225" alt="image" src="https://github.com/user-attachments/assets/51fd70c3-f0b8-4c59-a058-3b63ecd9d2b9" />

Now we need to work on the files a bit, starting with the `MonoBehavior` one ending in `.dat`, open it an hex editor of your choice, and it should look like this :

<img width="500" height="253" alt="image" src="https://github.com/user-attachments/assets/ada3d046-52d7-47f3-881c-a934584aa71d" />

Now let's focus on the `Decoded text` column, in here we will look for the **second** occurrence of the card name, ending in `.tga` :

<img width="500" height="596" alt="image" src="https://github.com/user-attachments/assets/e2994277-f701-4fab-9d10-476b3cef36e4" />

Then select all the bytes before that and remove them, so the beginning of the file should now look like this :

<img width="500" height="469" alt="image" src="https://github.com/user-attachments/assets/70adc01f-8ec4-4630-b809-413a9b6f503e" />

Now, we will select the `.tga` part and replace it with `.png`. After done, we will go to the bottom of the file to finish.

<img width="500" height="220" alt="image" src="https://github.com/user-attachments/assets/17102a8b-b2f9-4954-b054-c5d7e18ec597" />

In here, we will look for the end of the text, also marked by the end of the last number, select the bytes after and remove them too :

<img width="500" height="221" alt="image" src="https://github.com/user-attachments/assets/7ca9f902-28be-447d-a64b-0eb3fbabb9ea" />

And then save the file ! And you can also rename it to something like `Gcg_CardFace_Char_Avatar_Klee_Spine.atlas`.

> [!NOTE]
> What we just did was cleaning the raw export of the MonoBehavior, these types needs the file that the tool asked us to give that we didn't to parse them, so we exported as raw and removed the useless data, this worked because it was storing an .atlas file (which used to be a TextAsset before so that's why), but others MonoBehavior assets may not be that simple to extract !

Once this step is done, we *should* be able to go but a lot of tools won't support the `.skel` file, so you need to convert it. For that use [this tool](https://github.com/wang606/SpineSkeletonDataConverter) and run it using :

`skel2json.exe Gcg_CardFace_Char_Avatar_Klee_Spine.skel Gcg_CardFace_Char_Avatar_Klee_Spine.json`

After the conversion is done, you can use any online spine viewer like [this one](https://t-tonyo-maru.github.io/pub_web_spine-web-player-custom/) to test by giving it your `.atlas`, `.png` and `.json`.

<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/af71c1af-aeb4-4b82-9f8c-13fded2c7b47" />

> [!INFO]
> The GCG cards use something called spine for animations, you can search on the internet for any spine tool to work on them or edit them

## Additional case, the animation still doesn't work !

In some cases, after importing your 3 files the tool may still fail to preview the card, this can happen if the json was improperly made, like in the case of Citlali :

<img width="500" height="486" alt="image" src="https://github.com/user-attachments/assets/07545aee-4858-48f2-8fe2-697ce0eeed7c" />

To fix that, we will open the `.json` file in a JSON editor or validator and search for syntax errors :

<img width="500" height="162" alt="image" src="https://github.com/user-attachments/assets/1a2ab9d9-9a28-47b3-a42a-c4fb3023cda7" />

By clicking on the first error, we can see where the issue is :

<img width="500" height="81" alt="image" src="https://github.com/user-attachments/assets/d65a63b1-9120-4923-bab8-a2f6edc2adb0" />

The name was ending with "\" which was escaping the quote and breaking the syntax, so let's open it in a text editor and remove the backslash.

Just to make sure there aren't any other issues let's validate the json again :

<img width="500" height="59" alt="image" src="https://github.com/user-attachments/assets/898f7b4a-511f-4f52-b80e-fc560d194984" />

Perfect ! Now let's try loading the 3 files again.

<img width="500" height="249" alt="image" src="https://github.com/user-attachments/assets/6880ab3a-0621-4d4f-a467-986557d4f2ab" />

Looks good, so that's it, we are fully done now (●'◡'●)


***

# Common Problems

* My texture has an alpha channel and the resulting animation has gray seams between segments of the model -> you need to ensure the texture is [premultiplied](https://en.wikipedia.org/wiki/Alpha_compositing#Straight_versus_premultiplied) and that the renderer also has the correct setting enabled. This is sometimes abbreviated as "PMA".

* I enabled premultiplication but now I have high-contrast artifacting over the transparent regions of each segment -> you need to ensure the source texture is actually premultiplied. Some Unity games store the texture with a straight alpha, and you may need to manually premultiply the PNGs exported by Studio.


# [📑 Now, with all we've seen so far, you should know roughly everything required for the basics of the tool. You can still look at common issues page if necessary, otherwise have fun !](https://github.com/Escartem/AnimeStudio/wiki/Common-Issues)