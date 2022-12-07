# Class TriangleSoundChannel
## Definition
**Namespace**: SoundMaker.Sounds.SoundChannels  
**Assembly**: SoundMaker.dll    

This generates triangle wave.

```cs
public class TriangleSoundChannel : SoundChannelBase
```

### Inheritance
[Object](https://docs.microsoft.com/dotnet/api/system.object) -> [[SoundChannelBase]] -> TriangleSoundChannel  

### Implements
* ISoundChannel

## Constructors
### TriangleSoundChannel(int, SoundFormat, PanType, int)
**Declaration**
```csharp
public TriangleSoundChannel(int tempo, SoundFormat format, PanType panType, int capacity)
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  int  |  Quarter note/rest per minute.  |
|  [[SoundFormat]]  |  Format of the sound.  |
|  [[PanType]]  |  Direction of hearing.  |
|  int  |  The total number of sound components the internal data structure can hold without resizing.  |

### TriangleSoundChannel(int, SoundFormat, PanType)
**Declaration**
```csharp
public TriangleSoundChannel(int tempo, SoundFormat format, PanType panType)
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  int  |  Quarter note/rest per minute.  |
|  [[SoundFormat]]  |  Format of the sound.  |
|  [[PanType]]  |  Direction of hearing.  |

## Methods
### GenerateWave()
**Declaration**
```csharp
public override ushort[] GenerateWave()
```

**Returns**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  ushort[]  |  The array of wave data.  |