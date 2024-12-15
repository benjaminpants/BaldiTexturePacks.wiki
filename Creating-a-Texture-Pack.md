# Creating a new texture pack
Just copy the template pack, put it in `BALDI_Data/StreamingAssets/Texture Packs`, and edit pack.json to change the information to be specific to your pack. Nothing else is necessary and the pack should be identified by the game.

# Porting an old texture pack
To port an old texture pack, edit pack.json and change the version number to 6. Delete Overrides.json and rename Subtitles.json to Subtitles_English.json

You should also rename Audio to SoundObjects and create a new folder named AudioClips. You may have to reference the README.txt file in the AudioClips and SoundObjects folders inside of the core pack to figure out which files go where, and which ones you might have to rename.