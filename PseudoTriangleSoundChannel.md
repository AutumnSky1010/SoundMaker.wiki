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
* [[ISoundChannel]]
* Ver 2.2.0 ~ [IEnumerable\<ISoundComponent\>](https://learn.microsoft.com/ja-jp/dotnet/api/system.collections.generic.ienumerable-1)

## Constructors
### PseudoTriangleSoundChannel(int, SoundFormat, PanType, int)
**Declaration**
```csharp
public PseudoTriangleSoundChannel(int tempo, SoundFormat format, PanType panType, int capacity)
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  int  |  Quarter note/rest per minute.  |
|  [[SoundFormat]]  |  Format of the sound.  |
|  [[PanType]]  |  Direction of hearing.  |
|  int  |  The total number of sound components the internal data structure can hold without resizing.  |

**Exceptions**
|  Exception  |  Desctiption  |
| ---- | ---- |
|  [ArgumentOutOfRangeException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception?view=net-7.0)  |  Tempo must be non-negative and greater than 0.  |
|  [ArgumentOutOfRangeException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception?view=net-7.0)  |  Index must be non-negative and greater than 0.  |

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

**Exceptions**
|  Exception  |  Desctiption  |
| ---- | ---- |
|  [ArgumentOutOfRangeException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception?view=net-7.0)  |  Tempo must be non-negative and greater than 0.  |
|  [ArgumentOutOfRangeException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception?view=net-7.0)  |  Index must be non-negative and greater than 0.  |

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