# Class SoundWaveChunk
## Definition
**Namespace**: SoundMaker.WaveFile  
**Assembly**: SoundMaker.dll    

Chunk of sound data for the .wav file.

```cs
public class SoundWaveChunk : IChunk
```

### Inheritance
[Object](https://docs.microsoft.com/dotnet/api/system.object) -> SoundWaveChunk  

### Implements
* [[IChunk]]

## Constructors
### SoundWaveChunk(byte[])
**Declaration**
```csharp
public SoundWaveChunk(byte[] soundWave)
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  byte[]  |  The array of sound wave to write to the .wav file. |

## Properties
### Size
**Declaration**
```csharp
public uint Size { get; }
```
**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  uint  |  Size of the wave data.  |

## Methods
### GetBytes()
Get array of this chunk.  
**Declaration**
```csharp
public byte[] GetBytes()
```

**Returns**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  byte[]  |  Array of this chunk to write to the .wav file.  |