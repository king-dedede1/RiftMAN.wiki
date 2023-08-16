The `Memory` class contains static methods that assist in reading/writing/allocating game memory.

# Reading from memory
`public static byte[] Read(uint size, ulong baseaddr, params ulong[] offsets`

Reads game memory from a pointer path and returns it as an array of bytes.

`size` - the number of bytes to read

`baseaddr` - the base address to read from, offset from the game's main module (RiftApart.exe)

`offsets` - a list of offsets for a pointer path. If you're reading from a static address, you can leave this blank.

There are also other methods that return specific data types instead of byte arrays:

`public static int ReadInt(ulong baseaddr, params ulong[] offsets)`

`public static byte ReadByte(ulong baseaddr, params ulong[] offsets)`

`public static float ReadFloat(ulong baseaddr, params ulong[] offsets)`

`public static double ReadDouble(ulong baseaddr, params ulong[] offsets)`

By default all base addresses are offset from the game's main module. If you want to read memory from somewhere else, there is an overloaded Read() that can do this:

`public static byte[] Read(bool addGameOffset, uint size, ulong baseaddr, params ulong[] offsets)`

# Writing to memory

`public static void Write(byte[] bytes, ulong baseaddr, params ulong[] offsets)`
Writes game memory to the end of a pointer path.

`bytes` - the bytes to write.

`baseaddr` - the base address, offset from the game's main module

`offsets` - a list of offsets for the pointer path, can be left blank if you are writing to a static address

There are also other methods that write specific data types instead of byte arrays:

`public static void WriteInt(int value, ulong baseaddr, params ulong[] offsets)`

`public static void WriteByte(byte value, ulong baseaddr, params ulong[] offsets)`

`public static void WriteFloat(float value, ulong baseaddr, params ulong[] offsets)`

`public static void WriteDouble(double value, ulong baseaddr, params ulong[] offsets)`

By default all base addresses are offset from the game's main module. If you want to write memory to somewhere else, there is an overloaded Write() that can do this:

`public static void Write(bool addGameOffset, byte[] bytes, ulong baseaddr, params ulong[] offsets)`

# Allocating memory
```
public static ulong Malloc(ulong startAddr, int size)
```
Allocates a block of `size` bytes in the game's memory, near `startAddr`. If you do not have a preference for where the block is, pass in 0.

```
public static void Mfree(ulong addr)
```
Frees the memory allocated by Malloc().

`addr` - a pointer to the block to free, must be the one returned by Malloc()
