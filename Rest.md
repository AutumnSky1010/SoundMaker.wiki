# Class Rest
## Definition
**Namespace**: SoundMaker.Sounds.Score  
**Assembly**: SoundMaker.dll    

The rest.  

```cs
public class Rest : BasicSoundComponentBase
```

### Inheritance
[Object](https://docs.microsoft.com/dotnet/api/system.object) -> [[BasicSoundComponentBase]] -> Rest  

### Implements
* [[ISoundComponent]]

## Constructors
### Rest(LengthType, bool)
**Declaration**
```csharp
public Rest(LengthType length, bool isDotted = false)
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  [[LengthType]]  |  Length (ex. "quarter" note)  |
|  bool  |  Is note/rest dotted.  |

## Methods
### GenerateWave(SoundFormat, int, int, WaveTypeBase)
**Declaration**
```csharp
public abstract ushort[] GenerateWave(SoundFormat format, int tempo, int length, WaveTypeBase waveType);
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  [[SoundFormat]]  |  The format of the sound.  |
|  int  |  Quarter note/rest per minute.  |
|  int  |  Length of the array.  |
|  [[WaveTypeBase]]  |  Type of wave.  |

**Returns**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  ushort[]  |  The array of wave data.  |

**Exceptions**
|  Exception  |  Desctiption  |
| ---- | ---- |
|  [ArgumentOutOfRangeException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception?view=net-7.0)  |  Tempo must be non-negative and greater than 0.  |
|  [ArgumentOutOfRangeException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception?view=net-7.0)  |  Length must be non-negative.  |

### GenerateWave(SoundFormat, int, WaveTypeBase)
**Declaration**
```csharp
public abstract ushort[] GenerateWave(SoundFormat format, int tempo, WaveTypeBase waveType);
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  [[SoundFormat]]  |  The format of the sound.  |
|  int  |  Quarter note/rest per minute.  |
|  [[WaveTypeBase]]  |  Type of wave.  |

**Returns**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  ushort[]  |  The array of wave data.  |

**Exceptions**
|  Exception  |  Desctiption  |
| ---- | ---- |
|  [ArgumentOutOfRangeException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception?view=net-7.0)  |  Tempo must be non-negative and greater than 0.  |