# Struct RIFFChunk
## Definition
**Namespace**: SoundMaker.WaveFile  
**Assembly**: SoundMaker.dll  

Chunk of RIFF for the .wav file.

```cs
public struct RIFFChunk : IChunk
```

### Inheritance
[Object](https://docs.microsoft.com/dotnet/api/system.object) -> RIFFChunk  

### Implements
* [[IChunk]]

## Constructors
### RIFFChunk(uint)
**Declaration**
```csharp
public RIFFChunk(uint Size)
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  uint  |  The number of 8 byte subtracted from the overall file size.  |

## Methods
### name
**Declaration**
```csharp
public byte[] GetBytes()
```

**Returns**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  byte[]  |  Array of this chunk to write to the .wav file.  |