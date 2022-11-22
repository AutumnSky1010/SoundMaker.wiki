# Class Note
## Definition
**Namespace**: SoundMaker.Sounds.Scores  
**Assembly**: SoundMaker.dll    

The note.  

```cs
public class Note : BasicSoundComponentBase
```

### Inheritance
[Object](https://docs.microsoft.com/dotnet/api/system.object) -> [[BasicSoundComponentBase]] -> Note  

### Implements
* [[ISoundComponent]]

## Constructors
### Note(Scale, uint, LengthType, bool)
**Declaration**
```csharp
public Note(Scale scale, uint scaleNumber, LengthType length, bool isDotted = false)
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  [[Scale]]  |  Scale of the note.  |
|  uint  |  Sound height number. (C"4" is middle C.)  |
|  [[LengthType]]  |  Length (ex. "quarter" note)  |
|  bool  |  Is note/rest dotted.  |

## Properties
### Hertz
**Declaration**
```csharp
public double Hertz { get; } = 0d;
```
**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  double  |  Hertz of the sound.  |

### Volume
**Declaration**
```csharp
public int Volume { get; set;}
```
**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  int  |  Volume of the sound.(0 ~ 100) Default volume is 100;  |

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