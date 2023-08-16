For a mod to be recognized it must have a file named `mod.json` in the root of the mod folder. The mod.json file defines metadata about the mod as well as pointing to other files used to load the mod. The mod.json file is loaded when RiftMAN starts up and when the refresh button is clicked. The other files in the folder are not loaded until the mod is enabled.

## mod.json structure

`Name` (required) - the name of your mod, showed in the mod list

`Description` (optional) - the description of your mod

`ModVersion` (optional) - a string that represents the version of your mod

`AuthorName` (optional) - your name

`GameVersions` (required) - an array of strings specifying the game versions this mod is compatible with. Should be 4 numbers separated by periods. Keep in mind the RiftMAN API adds an extra 0 before the second number in the string (so a version that appears to be calles 1.808.0.0 is actually 1.0808.0.0)

`Patches` (optional) - an array of `PatchInfo`s that specify where patches should be loaded from disk, and written to memory

`Scripts` (optional) - an array of `ScriptInfo`s that specify where scripts should be loaded from disk, and their class name

## PatchInfo structure

`FilePath` (required) - The path to the binary file, relative to the mod.json file. (For example, if the mod.json and binary file are in the same folder, the FilePath will just be the name of the binary file.)

`Address` (required) - Where to write the patch's bytes to memory, in decimal, because json doesn't support hex numbers for some reason. Keep in mind the address is offset by the game main module's address (similar to how cheat engine writes static addresses as "RiftApart.exe"+12345, here you would just write the 12345.)

## ScriptInfo structure

`FilePath` (required) - The path to the .cs file. Same as FilePath in PatchInfo.

`ClassName` (optional) - The name of the script class in the .cs file. If this is not present, the file name is used by default. Use this if your class name is different from your file name.

## Example mod.json

```
{
    "Name":"My Mod",
    "Description":"This mod does a lot of interesting things.",
    "ModVersion":"1.0",
    "AuthorName":"John",
    "GameVersions":
    [
        "1.0808.0.0"
    ],
    "Patches":
    [
        {
            "FilePath":"patch1.bin",
            "Address":123456789
        }
    ],
    "Scripts":
    [
        {
            "FilePath":"Script1.cs"
        },
        {
            "FilePath":"Script2.cs",
            "ClassName":"OtherScript"
        }
    ]
}
```

