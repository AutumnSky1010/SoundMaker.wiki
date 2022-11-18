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