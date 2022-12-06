# Class PseudoTriangleSoundChannel
## Definition
**Namespace**: SoundMaker.Sounds.SoundChannels  
**Assembly**: SoundMaker.dll    

This generates pseudo triangle wave.

```cs
public class TriangleSoundChannel : SoundChannelBase
```

### Inheritance
[Object](https://docs.microsoft.com/dotnet/api/system.object) -> [[SoundChannelBase]] -> PseudoTriangleSoundChannel  

### Implements
* ISoundChannel

## Constructors
### PseudoTriangleSoundChannel(int, SoundFormat, PanType, int)
**Declaration**
```csharp
public PseudoTriangleSoundChannel(int tempo, SoundFormat format, PanType panType, int componentsCount)
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  int  |  Quarter note/rest per minute.  |
|  [[SoundFormat]]  |  Format of the sound.  |
|  [[PanType]]  |  Direction of hearing.  |
|  int  |  Count of sound components.  |

### PseudoTriangleSoundChannel(int, SoundFormat, PanType)
**Declaration**
```csharp
public PseudoTriangleSoundChannel(int tempo, SoundFormat format, PanType panType)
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