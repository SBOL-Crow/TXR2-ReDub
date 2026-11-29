# TXR2-ReDub
An extensive retranslation of Tokyo Xtreme Racer 2 and Tokyo Highway Challenge 2.
# Features
- **All 372 Rivals have received newly updated descriptions.** 

Translated from the original Japanese text while ensuring it still flows naturally, you can now experience the story as Genki originally intended. The descriptions for each subleader have also been revised, allowing players to find and defeat them much more easily without needing to consult a guide or ask for help.
- **All 372 Rivals have had their original names restored.**

Utilizing the full two lines of space each rival has that often went unused in the international versions, all street names (with the exception of #90, Unstoppable Black Dragon's Dream, and #215, Coldhearted Emotionless Nobleman due to character limits) have been faithfully restored.

- **Rivals that were weakened were buffed back to their original state.**

Certain rivals like Wolf's Requiem, Gloomy Angel, and Shadow Rebel were nerfed very hard during the localization process and became much easier to defeat. In most cases, Crave simply opted to reduce the level of their parts. However, for many late game bosses, they also greatly reduced their potential top speed through gear ratio adjustments, making them even easier to defeat on Wangan or Shinkanjou CW. Any rival affected by these nerfs has had their part/tuning setups from the original release restored.

- **Rival cars from the original release have been restored.**

Crave swapped or modified a few rival cars while localizing the game, but ended up reverting these changes when Zero rolled around. The most notable example of this occurs with Gamer Racer and Drift Queen. Most of these changes were undone with the goal of providing players a better look at the cars some rivals actually debuted with. **Currently, rivals with NTSC-U/PAL exclusive cars continue to use them since the process of editing the starting car list to unlock these cars by default hasn't been figured out yet. I would appreciate any help with this.**

- **All two-tone colors were restored.**

Crave tweaked a lot of rival cars during the localization process to only display one primary color, despite having unique RGB values for both paintable parts in the original release. While some rivals were generally unaffected by these changes (Kamikaze Koji due to only having one visible color), some had rather garish colors that from the perspective of a casual player, seemed to all be undone one game later. Every original paint scheme is restored as part of the mod.

- **All menu text, including car and part descriptions, was revised and restored.**
  
Originally, the car and part descriptions gave off the impression they were written by someone who had very little interest in the tuning scene. Often containing rather unspecific terms like "Full race tune", the detailed descriptions from the original were restored allowing players to know *exactly* what is going into their ride. This also clues the average player in on mechanics that they'd normally have no idea about thanks to Crave's laziness, like tire wear and body rigidity. A majority of system text was also cleaned up to read more smoothly.

- **All original B.A.D names, including the special starting names, have been translated and restored back to their original forms.**

Crave took many creative liberties with the numerous nouns and adjectives that form the B.A.D Name system present in SB2. Specifically, a lot of the potential early names were overly negative (Worthless, Rat) while other nouns/adjectives (Nightmare, Phantasmic) are completely different from their intended form. After extensive transcribing via Google's OCR using the official guidebook before translation and implementation, all 240 nouns and adjectives from the original release are now available to obtain.

# Installation
Before downloading the latest release, navigate to the folder that contains your copy of TXR2/THC2 and check the file extension affixed to your game's cue file. These are separate from the .BIN tracks that contain the game's raw data and are often self-titled: for example, Tokyo Xtreme Racer 2 [USA].xxx. If the file extension is listed as `.GDI`, then you will be able to install the patch without issue. If the file extension is instead `.CUE/.CDI`, then you will need to find a .GDI version of the game before continuing.

.CUE/.CDI versions of the game are buggy, heavily compressioned versions that were made to fit within the limits of a normal CD. Because the data placement and memory ranges are quite different from a standard copy due to the extensive compression used, the patch will not work on these versions and **it can even permanently brick your copy if you decide to ignore the checksum validation Delta Patcher uses**. Thankfully, with how old the game is nowadays, .GDI versions of both TXR2 and THC2 are relatively easy to find with some basic Googling.

Once you have a clean .GDI rip of the game and have successfully downloaded and installed [Delta Patcher](https://www.romhacking.net/utilities/704/), open Delta Patcher and in the "Original file" selection, navigate to and select Track 3.bin (roughly 1.1GB in size, file name may differ slightly) in your folder containing TXR2/THC2. From here, simply select the suitable patch for your version of the game (TXR2ReDub2025.xdelta for TXR2, and likewise for THC2), then click "Apply patch". The patch is a bit larger than usual due to the amount of text that was changed, so give it a minute or two if you're on a slower system.

Once the patch has finished installing, you're free to boot up the game and enjoy the new changes. I recommend installing this before beginning a new playthrough for the best experience possible.

# Issues
Being a perfectionist, there's a few nagging things with this mod that I'm unable to fix due to my lack of knowledge regarding the game's code. Realistically, while most players would not bat an eye at these, I cannot consider this truly complete until they are tended to. I would appreciate any help or insight with the following:
- The introductory cutscene that plays in NTSC-J was NOPed in the international versions. Translating and reinserting the FMV back into the game is the easy part as documentation and tools for SFDs (the proprietary video format Sega used for the Dreamcast) is rather extensive. The hard part is finding the code necessary for handling the playback of the FMV in-game, as nobody seems to have ever poked around in that particular range or messed with the game that deeply.
- Car textures for vehicles like the 86s, Hondas, and WRXs were altered quite significantly, with quite a few having very ugly black bars in place of the faux badging Genki had created. A year or two ago when I was still actively updating the mod, I had attempted to look into this by searching for Dreamcast texture headers (PVRT and GBIX) in the game's memory while it was running to see if I could get any leads, and couldn't find anything. Going off what others have found, the car textures and other such files like the ones used on the course are packed together as a .BIN file, which all just so happened to have all of its associated info stripped by Genki. Curiously, I happened upon a Chinese retranslation of SB2 that had edited MENU.AFS textures, so it's clearly possible to mess with these archives and repack them successfully.
