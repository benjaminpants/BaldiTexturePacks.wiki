# What is a "SpriteSwap?"
As you make your texture pack, you almost certainly have come across a few sprite sheets, and almost certainly have been annoyed by their confines, needing to adhere to size is already annoying enough, but then you have to worry about invisible boundaries?

Well, a "SpriteSwap" is a json file that, for supported objects, allows you to completely replace certain sprites with any image you want, regardless of resolution.

# How to create a SpriteSwap
In order to create a SpriteSwap, create a json file with any name you want, then, read the README in the core/SpriteSwaps folder. It gives you information on what objects are supported, which in most cases doesn't matter. Below that, it shows you all the available sprites to get "swapped" and information about them. You can replace sprites that aren't listed, but you'll have to find the name for them yourself.

Below is an example of a spriteswap used to switch out Baldi's sprites.

```
{
	"Slap_Sheet_0":{
		"Sprite":"SlapAlt1.png",
		"PixelsPerUnit":32,
		"Pivot":[0.5,0.5]
	},
	"Slap_Sheet_1":{
		"Sprite":"SlapAlt2.png",
		"PixelsPerUnit":32,
		"Pivot":[0.5,0.5]
	},
	"Slap_Sheet_2":{
		"Sprite":"SlapAlt3.png",
		"PixelsPerUnit":32,
		"Pivot":[0.5,0.5]
	},
	"Slap_Sheet_3":{
		"Sprite":"SlapAlt4.png",
		"PixelsPerUnit":32,
		"Pivot":[0.5,0.5]
	},
	"Slap_Sheet_4":{
		"Sprite":"SlapAlt5.png",
		"PixelsPerUnit":32,
		"Pivot":[0.5,0.5]
	}
}
```

In the SpriteSwaps folder, you would put in PNGs with the names the same as the sprite key, in this case, for this swap to work, you'd need to create pngs named SlapAlt1-5. Unlike texture replacements, these can be any size. For bigger images, you might need to tweak PixelsPerUnit.