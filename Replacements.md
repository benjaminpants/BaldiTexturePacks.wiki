# What is a "Replacement?"
A Replacement is a very powerful json file that goes in the Replacement directory of your texture packs. They can manipulate the properties of certain objects that would otherwise be unmodifiable, such as fog colors or the colors and positions of the numbers on the math machines.

# How to create a Replacement.
Due to their complicated nature, they are not very beginner friendly. In order to truly utilize Replacements, I suggest installing [UnityExplorer](https://github.com/sinai-dev/UnityExplorer) to properly view all potential targets.

If you are simply porting an old pack, I suggest going to the StreamingAssets/Modded/mtm101.rulerp.baldiplus.texturepacks folder, as these contain the replacements used to make legacy packs functional. Simply replace the % sign with the value you want.

Note that for colors, they are now RGBA, and are any decimal number from 0-1 instead of an integer from 0-255.

# Examples
Below are some examples of Replacements and what they do.

### Rainbow Math Machines

```json
{
	"Name":"MathMachine:*",
	"Children": [
		{
			"Name":"TextMeshPro:Num1",
			"Children": [],
			"Replacements":{
				"color":"1 0 0 1"
			},
		},
		{
			"Name":"TextMeshPro:Operator",
			"Children": [],
			"Replacements":{
				"color":"0 1 0 1"
			},
		},
		{
			"Name":"TextMeshPro:Num2",
			"Children": [],
			"Replacements":{
				"color":"0 0 1 1"
			},
		}
	],
	"Replacements": {}
}
```

This makes the first digit red, the operator green, and the second digit blue.

### Blue YTP Counter

```json
{
	"Name":"HudManager:MainHud",
	"Children": [
		{
			"Name":"Transform:PointsDisplay",
			"Children": [
				{
					"Name":"Image:Display",
					"Children": [
						{
							"Name":"TMP_Text:Points_TMP",
							"Children": [],
							"Replacements":{
								"color":"0 0 1 1"
							},
						},
					],
					"Replacements": {},
				},
			],
			"Replacements":{}
		}
	],
	"Replacements": {}
}
```

This makes the text belonging to the YTP counter blue.

### Notebook Text Underline

```json
{
	"Name":"HudManager:MainHud",
	"Children": [
		{
			"Name":"TMP_Text:Notebook Text",
			"Children": [],
			"Replacements":{
				"fontStyle":"Underline"
			}
		}
	],
	"Replacements": {}
}
```

This adds an underline to the notebook text.

### "Salt" Test

```json
{
	"Name":"LookAtGuy:*",
	"Children": [
		{
			"Name":"fog",
			"Children": [],
			"Replacements":{
				"color":"1 1 1 1",
				"startDist":"10",
				"maxDist":"10",
			},
		},
	],
	"Replacements": {}
}
```

This makes the fog that The Test inflicts white and significantly denser.