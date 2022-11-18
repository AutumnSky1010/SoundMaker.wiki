# Struct FormatChunk
## Definition
**Namespace**: SoundMaker.WaveFile  
**Assembly**: SoundMaker.dll  

Chunk of format for the .wav file.

```cs
public struct FormatChunk : IChunk
```

### Inheritance
[Object](https://docs.microsoft.com/dotnet/api/system.object) -> FormatChunk
### Implements
* [[IChunk]]

## Properties
### SamplingFrequency
**Declaration**
```csharp
public uint SamplingFrequency { get; }
```
**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  uint  |    |

### BitRate
**Declaration**
```csharp
public ushort BitRate { get; }
```
**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  ushort  |    |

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