# Class SquareSoundChannel
## Definition
**Namespace**: SoundMaker.Sounds.SoundChannels  
**Assembly**: SoundMaker.dll    

This generates square wave.

```cs
public class SquareSoundChannel : SoundChannelBase
```

### Inheritance
[Object](https://docs.microsoft.com/dotnet/api/system.object) -> [[SoundChannelBase]] -> SquareSoundChannel  

### Implements
* ISoundChannel

## Constructors
### SquareSoundChannel(int, SoundFormat, PanType, int)
**Declaration**
```csharp
public SquareSoundChannel(int tempo, SoundFormat format, PanType panType, int capacity)
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  int  |  Quarter note/rest per minute.  |
|  [[SoundFormat]]  |  Format of the sound.  |
|  [[PanType]]  |  Direction of hearing.  |
|  int  |  The total number of sound components the internal data structure can hold without resizing.  |

### SquareSoundChannel(int, SoundFormat, PanType)
**Declaration**
```csharp
public SquareSoundChannel(int tempo, SoundFormat format, PanType panType)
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