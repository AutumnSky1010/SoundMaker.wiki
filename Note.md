# Class Note
## Definition
**Namespace**: SoundMaker.Sounds.Score  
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
public Note(Scale scale, uint scaleNumber, LengthType length, bool isDotted = false) : base(length, isDotted)
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  [[Scale]]  |  Scale of the note.  |
|  uint  |  Sound height number. (C"4" is middle C.)  |
|  [[LengthType]]  |  Length (ex. "quarter" note)  |
|  bool  |  Is note/rest dotted.  |

**Exceptions**
|  Exception  |  Desctiption  |
| ---- | ---- |
|  [ArgumentException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentexception?view=net-7.0)  |  Scale and scale number must be only the range of sound that the piano can produce.  |

### Note(Scale, uint, LengthType, bool)
Easiness constructor(use case: construct Tie).Scale is "A4".  
**Declaration**
```csharp
public Note(LengthType length, bool isDotted = false) : base(length, isDotted)
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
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

### Scale
**Declaration**
```csharp
public Scale Scale { get; }
```
**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  [[Scale]]  |  Scale of the note.  |

### ScaleNumber
**Declaration**
```csharp
public int ScaleNumber { get; }
```
**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  int  |  Sound height number. (C"4" is middle C.)  |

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