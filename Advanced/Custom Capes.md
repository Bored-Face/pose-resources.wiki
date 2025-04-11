## How to add a custom cape to P.O.S.E.

To add a custom cape to the P.O.S.E. resource pack, follow these steps:

1. **Add the Cape File**

   Place the cape file (in `.png` format) into the following directory:
   `assets/bored-face.pose/textures/cape/`
   Rename the file to match the cape's name **in all lowercase letters**.
   Example: `My Cape.png` → `my_cape.png`

2. **Copy and Rename the Model File**

   Navigate to: `assets/bored-face.pose/models/cape/`
   Here, you can copy any existing `.json` file e.g. `bored.json`, and rename it to your cape's name in all lowercase again.

   Example: `bored.json` → `my_cape.json`

3. **Update the Model File**
 
   In your newly renamed `.json` file replace the cape's name (in our case `bored`) with the capes's name in lowercase. See this example below:
 
   This...

   ```json
   {
   	"parent": "bored-face.pose:template/cape",
   	"textures": {
   		"cape": "bored-face.pose:players/bored"
   	}
   }
   ```
   ... will become that
   ```json
   {
   	"parent": "bored-face.pose:template/cape",
   	"textures": {
   		"cape": "bored-face.pose:players/my_cape"
   	}
   }
   ```

4. **Update the Item File**

   Navigate to: `assets/bored-face.pose/items/` and open `cape.json`.

   **Make sure to select the right folder. It is not `.../models/item/` or `.../textures/item/`!**

   Inside the file, you'll find a list of all capes:

   ```json
   {
   	"model": {
   		"property": "custom_model_data",
   		"type": "minecraft:select",
   		"cases": [
   			{
   				"model": {
   					"type": "minecraft:model",
   					"model": "bored-face.pose:cape/15th_anniversary"
   				},
   				"when": "15th_anniversary"
   			},
   			{
   				"model": {
   					"type": "minecraft:model",
   					"model": "bored-face.pose:cape/birthday"
   				},
   				"when": "birthday"
   			},
   			...
   		]
   	}
   }
   ```
   
   You'll now have to duplicate one of these sections and replace its names (the one at the end of `"model"`, and the one in `"when"`) with your capes's name in lowercase (in our case `my_cape`). See this example snippet below:

   ```json
   {
   	"model": {
   		"property": "custom_model_data",
   		"type": "minecraft:select",
   		"cases": [
   			...
   			{
   				"model": {
   					"type": "minecraft:model",
   					"model": "bored-face.pose:cape/my_cape"
   				},
   				"when": "my_cape"
   			},
   			...
   		]
   	}
   }
   ```

5. **Done!**
   That's it! Your custom cape is now integrated into the resource pack and ready to use.

   See [the pose-data wiki](https://github.com/Bored-Face/pose-data/wiki/Custom-Capes) on how to add it to the Smartphone of your world or server.
