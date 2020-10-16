# Tools

A new modding system has been implemented for P2CE that makes content mounting and overriding much simpler and reliable. One of these tools is the [Modwrapper](mod-creation), which is used to launch the Steam installation of P2CE with your mod content on top. This works better than usual sourcemods that mount other games via gameinfo.txt because modwrapper works across all hard drives and can make the mod run under its own SteamAppID (For Steam mods).

**Note:** All old modding approaches still work. These tools only add features, not break old ones.

# Assetbuilder

The open source [AssetBuilder](https://github.com/ChaosInitiative/AssetBuilder) can be used to automate tasks like model compilation, caption compilation, VPK packing and even for publishing the mod to Steam.

## Folder Structure

Assetbuilder expects this structure:
```
root
- game           <= Contains modwrapper
- content        <= Contains uncompiled assets
```
The assetbuilder is used to automatically compile assets from `content` into your modwrapper.

**Note:** The content folder is for development only. Don't ship it!

## Creating the assets.json

The `assets.json` file is the configuration file for your assetbuilder build process. In your `content` folder, create an `assets.json` file and write something like this:  
(`your_mod_name` is the name, or 'namespace' of your content path. eg: `p2ce`, `revolution`...)
```json
{
    "defaults": {
        "project": "your_mod_name",
        "bin_appid": "440000",
        "build_order": [
            "sub:copymaterials",
            "ast:all",
            "sub:vpk"
        ]
    },
    "assets": [
        {
            "type": "model",
            "files": "your_mod_name/models/**/*.mc"
        }
    ],
    "subsystems": {
        "copymaterials": {
        	"module": "assetbuilder.subsystems.syncfolder",
        	"options": {
        		"from": "$(path.content)/your_mod_name/materials",
        		"to": "$(path.game)/your_mod_name/materials",
                "files": ["**/*"],
                "delete": true
        	}
        },
        "vpk": {
            "module": "assetbuilder.subsystems.vpk",
            "options": {

                "packfiles": [
                    {
                        "prefix": "pak01",
                        "input": "$(path.game)/your_mod_name",
                        "files": [
                            "cfg/config_default.cfg",
                            "cfg/moddefaults*.txt",
                            "cfg/modsettings.cfg",
                            "cfg/mounts.kv",
                            "cfg/*.ekv",
                            "expressions/**/*",
                            "materials/**/*",
                            "models/**/*",
                            "panorama/**/*",
                            "particles/**/*",
                            "resource/**/*",
                            "scenes/**/*",
                            "scripts/**/*",
                            "sound/**/*"
                        ],
                        "exclude": [
                            "*.ain"
                        ]
                    }
                ]
            }
        }
    }
}
```
When run, the assetbuilder would now
* Compile all `.mc` files in `content/your_mod_name/models`
* Copy `content/your_mod_name/materials` to `game/your_mod_name/materials`
* Pack all the listed files in `game/your_mod_name` into a multi-chunk VPK called pak01

## Preparing assetbuilder
A json file alone won't build any assets. Go and clone the assetbuilder repo into `content/assetbuilder` (Or make it a submodule if you're using version control for your whole content folder, **which is advisable!!**)

**Note:** Python 3 must be installed!

```bash
cd content
git clone https://github.com/ChaosInitiative/AssetBuilder.git assetbuilder

# Or as a submodule
cd content
git submodule add https://github.com/ChaosInitiative/AssetBuilder.git assetbuilder
```

### Important! Python dependencies need to be installed
To install the required python dependencies run
```bash
cd content/assetbuilder
python3 -m pip install -r requirements.txt --user
```

You can now create a batch file to easily run the assetbuilder.
```bat
python3 ./assetbuilder/cli.py --path ./../ --threads 1 %*
pause
```

That should be it. For a full documentation on the assetbuilder, check the Wiki on the assetbuilder repo [here](https://github.com/ChaosInitiative/AssetBuilder/wiki)