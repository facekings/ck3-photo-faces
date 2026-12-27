<img src="icon.png" width="96" alt="Photo Faces">

# Photo Faces: photos → CK3 characters

[한국어](README.ko.md)

Turn a few photos of one person into a Crusader Kings III character. This is an app plus a mod. It does not imitate a face with sliders: the 3D face and the skin made from the photos are baked straight onto the game's head.

The app and the mod come in **English and Korean**. The app follows the language of your system, and the button at the top right switches it.

![Real game screens](docs/ingame.jpg)
Real CK3 screens: Karina and IU as rulers of Goryeo, Leonardo DiCaprio as King of France, and the Ruler Designer (bottom right). [Map screen](docs/ingame_map.jpg)

The head of the game itself is changed, not just painted over: the expressions of the game move it, and it gets wrinkles with age.

![Expressions: neutral, flirting, annoyed, pain, crying, grief](docs/expressions.jpg)
![Ages 25, 45, 65 and 85](docs/ages.jpg)

## Install
1. [**Get PhotoFacesSetup.exe**](../../releases/download/app-0.3/PhotoFacesSetup.exe) and open it.
2. The window looks at your PC and recommends the version that fits. Choose the ready-made faces you want, press **Next**, check the terms and press **Install**. It fetches everything it needs by itself.
3. Press **Open Photo Faces** at the end. From then on, use the icon on your desktop.

![The setup window](docs/setup_en.png)

| | CPU version | Graphics card version |
|---|---|---|
| Needs | any PC | NVIDIA with 6 GB of memory or more |
| Free space | 14 GB | 20 GB |
| One face from 4 photos (Ryzen 5600, RTX 4070) | about 4 min 10 s | about 3 min 50 s |

Both make practically the same face. Open the setup file again to change the version later.

- You need 64-bit Windows and CK3 1.21 (1.20 works too).
- Windows may show a blue "Windows protected your PC" screen, because this is a personal project without a paid signature. If you got the file from this page, choose **More info → Run anyway**. Its SHA-256 is given in the release.
- If it stops or the connection breaks, open it again and it goes on from there.
- To uninstall, delete the program folder (usually `C:\PhotoFaces`), the desktop icon and `Documents\Paradox Interactive\Crusader Kings III\mod\photo_faces.mod`. The faces you made are in that folder too: export them as ZIP in the app first if you want to keep them.

## How to use
1. Open **Photo Faces** and drop in photos of the same person. One works, 3 to 5 look closer.
2. Enter a name and press **Create face**. It takes about 4 minutes.
3. Press **Copy DNA**.
4. Turn on Photo Faces in your CK3 playset and paste the DNA on the appearance screen of the Ruler Designer. Match the sex first.

Photos where the face is large and sharp work best. Mix front and slightly turned views, and include photos without glasses. Black and white photos work too: one colour photo is enough for the real colours, otherwise they are a guess.

## Presets
![All preset faces](presets/faces.jpg)

20 historical people and politicians, 46 celebrities. Setup fetches all of them or only the ones you tick. To add somebody later, download the ZIP from the [release](../../releases/tag/presets) and add it with **Import ZIP** in the app (about 10 MB each, original photos not included). They work like any other face, including hair and sliders.

Photo sources and licences are in the [credits](presets/CREDITS.md).

## Good to know
- Checked in the real game: pasting DNA, the new hairstyles, and children made in the designer who take after their parent.
- Not checked yet: children born during play, the barber shop lists, and running together with CFP or EPE.
- How close the likeness gets depends on the person and the photos. Please open an [issue](../../issues) if something fails.

## Rights and care
- This is a personal fan project. It is not connected to or approved by Paradox Interactive or any person shown in the presets.
- **The presets show real people.** If you are one of them, or hold the rights, tell me in an [issue](../../issues) and I will take the preset down. Do not use them to impersonate, insult or sexualise anybody.
- The presets were made from freely licensed or public domain photos and paintings. Sources and licences are in [CREDITS](presets/CREDITS.md). A preset made from CC BY-SA photos has to be shared under the same terms (CC BY-SA).
- The mod contains changed CK3 files and values from game meshes. Those rights belong to Paradox Interactive.
- The InsightFace models the app uses are for **non-commercial research only**. They are fetched from their original source during setup. GNM is Apache 2.0 (Google).
- **Please do not change or republish the program without permission,** by hand or with AI tools. Downloading and using it is fine. The terms are in [LICENSE](LICENSE.md), the note for AI assistants in [AGENTS](AGENTS.md).
