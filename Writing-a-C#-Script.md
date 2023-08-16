A script is just some c# code that gets run at regular intervals. To make one, make a new cs file and add a class that extends `Script`, like this:
```
public class MyScript : Script
{

}
```
`Script` here is an abstract class that has 3 methods and 1 property. To add behavior to your script, override these methods.

## Start()
`Start()` is called once when the mod is enabled, before the first time the script is updated. To add it to your mod, add a method that overrides it:
```
public class MyScript : Script
{
    public override void Start()
    {
        // your code goes here
    }
}
```

## Update()
`Update()` is called at regular user-defined intervals. To add it to your mod, add a method that overrides it:
```
public class MyScript : Script
{
    public override void Update()
    {
        // your code goes here
    }
}
```

## Stop()

`Stop()` is called when the mod is disabled and the script is about to be unloaded. This is a good place to free any memory you may have allocated, or restore any game code you may have changed. To add it to your mod, add a method that overrides it:

```
public class MyScript : Script
{
    public override void Stop()
    {
        // your code goes here
    }
}
```

## Interval
`Interval` controls how long, in milleseconds, between times the script is updated. The default is 16, or about 60 times per second. To change it, override the property with a different value:
```
public class MyScript : Script
{
    // This script will update once per second.
    public override int Interval => 1000;
}
```
## Some additional info
Your script class is just like any other c# class. It can have methods, fields, properties, etc. Anything that you can do in a regular c# class you can do here. Additionally, you have access to the riftMAN assembly (`using riftMAN` and `using riftMAN.Mods` is included by default) so you can access static methods and members from classes like `Memory` (see [Working with Memory](https://github.com/king-dedede1/RiftMAN/wiki/Working-with-Memory)). There is also a static property `State` in the Script class that is type `RiftMANState`, you can use it to access riftMan's state, which allows you to get the game's version, PID, process handle, etc.

## Example scripts
This script shows a message box when it is started containing the game process's handle.
```
using System.Windows.Forms;

public class Handle : Script
{
    public override void Start()
    {
        MessageBox.Show($"Process Handle = {State.GameProcess.Handle}");
    }
}
```
This script gives you 1000 bolts every second.
```
public class MoneyHack : Script {
    // Player's bolts prior to enabling mod
    static int oldBolts = 0;

    // Run when the mod is enabled
    public override void Start() {
        oldBolts = Memory.ReadInt(0x52DB338, 0x910, 0x50, 0x298, 0x80);
        Memory.WriteInt(0, 0x52DB338, 0x910, 0x50, 0x298, 0x80);
    }

    // Run when the mod is disabled
    public override void Stop() {
        Memory.WriteInt(oldBolts, 0x52DB338, 0x910, 0x50, 0x298, 0x80);
    }

    // Run every second
    public override void Update() {
        int bolts = Memory.ReadInt(0x52DB338, 0x910, 0x50, 0x298, 0x80);
        bolts += 1000;
        Memory.WriteInt(bolts, 0x52DB338, 0x910, 0x50, 0x298, 0x80);
    }

    // Update this script every second
    public override int Interval => 1000;
}
```
This script allocates and deallocates memory.
```
public class Malloc : Script
{
    ulong allocatedMemory;
    public override void Start()
    {
        allocatedMemory = Memory.Malloc(0, 0x100);
    }

    public override void Stop()
    {
        Memory.Mfree(allocatedMemory);
    }
}
```
