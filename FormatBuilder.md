# Class FormatBuilder
## Definition
**Namespace**: SoundMaker  
**Assembly**: SoundMaker.dll    

Represents a class used to build SoundFormat and FormatChunk.  

```cs
public class FormatBuilder
```

### Version
2.2.0 ~

### Examples
```cs
var builder = FormatBuilder.Create()
    .WithFrequency(48000) // Or 44100. Otherwise, an ArgumentException is thrown.
    .WithBitDepth(16)     // Or 16. Otherwise, an ArgumentException is thrown.
    .WithChannelCount(2); // Or 1. Otherwise, an ArgumentException is thrown.

var waveFileFormat = builder.ToFormatChunk();
var soundFormat = builder.ToSoundFormat();
```

### Inheritance
[Object](https://docs.microsoft.com/dotnet/api/system.object) -> FormatBuilder  

## Methods
### Create()

**Declaration**
```csharp
public static SamplingFrequencyBuilder Create()
```

**Returns**  
|  Type  |  Desctiption  |
| ---- | ---- |
| The builder  |  Returns SamplingFrequencyBuilder, BitDepthBuilder, ChannelTypeBuilder, in that order. See examples for usage.  |

### ToFormatChunk()

**Declaration**
```csharp
public FormatChunk ToFormatChunk()
```

**Returns**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  FormatChunk |  The FormatChunk object.  |

### ToSoundFormat()

**Declaration**
```csharp
public SoundFormat ToSoundFormat()
```

**Returns**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  SoundFormat  |  The SoundFormat object.  |