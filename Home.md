# Welcome to the Sinco and Portilizen wiki!

This wiki will help you make source code mods, and soft-coded mods for Sinco and Portilizen!

## General preparations
In order to mod this game at all you need some things first:
1. Haxe 4.3.6 (version used by the lead developer: Sinco)
    > If there are later versions I would recommend installing them, might have to update some code, but latest features are always cool beans
2. Haxe flixel 6.1.0 (version used by the lead developer: Sinco)
    > If there are later versions I would recommend installing them, might have to update some code, but latest features are always cool beans
3. An IDE*, preferably Visual Studio Code
    > *Integrated Development Environment
4. Basic knowledge of programming in haxe (I feel like this one is obvious but it's whatever)
5. Sanity. You need, sanity. I promise you, especially with source code modding, you will need the ability to force your body not to blow your brains out at the stupid issues you will run into.
    > Optional
6. Insanity. The fact you want to learn any modding that isn't texture swaps mean you need ether a desire to complete throw out whatever sanity you have. Or the sheer autism needed to not care. 
    > Not optional in the slightest

## Source code modding
### Setup
1. Run `haxelib --global install hmm` and then `haxelib --global run hmm setup` to install hmm.json
2. Download the source code from the `main` or `main-indev` branch (`main` branch recommended for a functioning build).
3. Unzip the source code wherever you please
4. Run `hmm install`
5. Run `haxelib run lime setup` to set up Lime just in case
6. If you are targeting for native, you may need to run `lime rebuild <PLATFORM>` and `lime rebuild <PLATFORM> -debug`
7. `lime test <PLATFORM>` to build and launch the game for your platform (for example, `lime test windows`, `lime test hl -debug -watch` is recommended for rapid compiling and testing)

## Soft coded modding
### Setup
1. Download Sinco and Portilizen from [itch.io](https://sphis-sinco.itch.io/sinco-and-portilizen)
2. Unzip your game zip wherever you please
3. Go inside the folder created from unzipping the game
4. Go inside the `mods` folder
5. Make a new folder with your mod name (spaces not recommended)
6. Make a `meta.json` file
7. Edit the `meta.json` file to be something along the lines of:
```json
{
        "name": "Mod name",

        "credits": [
                "Person making the mod"
        ],

        "version": "1.0.0",
        "api_version": "0.1.4"
}
```
8. Run the game and go to your mods menu
9. Make sure your mod is enabled and that NO OTHER MODS ARE. Or you could, Idk, I just say it'd be easier without any other mods in the way