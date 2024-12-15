Modifying audio is a bit more complicated than it once was.
And WAV files must be used, no other format will be acknowledged by the mod.
There are two folders dedicated to modifying sound.

# SoundObjects
SoundObjects are a type of object used by Plus to manage most audio played by the game, and any sound that has a subtitle is required to be a SoundObject.

The SoundObjects folder in your Texture Pack is where most sound modifications will go. Instead of being based off of the name of the underlying audio file, it is now based off of the name of the SoundObject. This allows for things previously not possible, such as giving different sounds to things that share the same sound clip. (For example, the auto door and the elevator both use the same sound clips, but since they are separate SoundObjects, you can target them separately.

You can also modify the subtitles SoundObjects use, and the length of the subtitle. You do this via putting a json file as the same name as the SoundObject. Below is a recreation of the default 4 notebooks line as an override, to serve as an example.

```json
{
	"DurationOverride":17.3911,
	"KeyOverride":"Vfx_BAL_AllNotebooks_1",
	"TimedKeys":[
		{
			"key":"Vfx_4",
			"time":3.35,
			"encrypted":false
		},
		{
			"key":"Vfx_BAL_AllNotebooks_2",
			"time":4.25,
			"encrypted":false
		},
		{
			"key":"Vfx_BAL_AllNotebooks_3",
			"time":5.5,
			"encrypted":false
		},
		{
			"key":"Vfx_BAL_AllNotebooks_4",
			"time":8.8,
			"encrypted":false
		},
		{
			"key":"Vfx_BAL_AllNotebooks_5",
			"time":15.5,
			"encrypted":false
		},
	]
}
```

You can not include DurationOverride, KeyOverride, or TimedKeys and they will be set to the vanilla values for that SoundObject.
Or, you can use -1 for DurationOverride and "" for KeyOverride to indicate that the default values should be used for those properties, while still including them in the json.

Another feature exclusive to SoundObjects is sound variation. If you wanted to have 3 slap sounds that get chosen at random, you can put 3 wav files in the SoundObjects folder and name them like so:
* BAL_Slap.wav
* BAL_Slap.1.wav
* BAL_Slap.2.wav

Note that you must have one with the original name, otherwise the others will get ignored.
_It is advised to not use this for extra voice lines, as all sound variations have to share the same subtitle._

# AudioClips
AudioClips, with certain exceptions, are ambient sounds or sounds not vital enough to gameplay to get a sound. Just look at the README.txt in the core AudioClips folder for a list of which sounds those are. Just put a WAV of the same name to replace it, nothing special here.

# Midis
For midis, core has a list of valid midi names used by the game. Put a .mid file in the midi folder to replace it.