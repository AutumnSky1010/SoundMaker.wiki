# Abstract class BasicSoundComponentBase
## Definition
**Namespace**: SoundMaker.Sounds.Score  
**Assembly**: SoundMaker.dll    

Provides a base class for a basic sound component to inherit from.

```cs
public abstract class BasicSoundComponentBase : ISoundComponent
```

### Inheritance
[Object](https://docs.microsoft.com/dotnet/api/system.object) -> BasicSoundComponentBase  

### Implements
* [[ISoundComponent]]

## Constructors
### BasicSoundComponentBase(LengthType, bool)
**Declaration**
```csharp
public BasicSoundComponentBase(LengthType length, bool isDotted)
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  [[LengthType]]  |  Length (ex. "quarter" note)  |
|  bool  |  Is the note/rest dotted.  |

## Properties
### Length
**Declaration**
```csharp
public LengthType Length { get; }
```
**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  [[LengthType]]  |  Length (ex. "quarter" note)  |

### IsDotted
**Declaration**
```csharp
public bool IsDotted { get; }
```
**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  bool  |  Is the note/rest dotted.  |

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

### GetWaveArrayLength(SoundFormat, int)
**Declaration**
```csharp
public int GetWaveArrayLength(SoundFormat format, int tempo)
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  [[SoundFormat]]  |  The format of the sound.  |
|  int  |  Quarter note/rest per minute.  |

**Returns**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  int  |  Length of the sound array.  |

**Exceptions**
|  Exception  |  Desctiption  |
| ---- | ---- |
|  [ArgumentOutOfRangeException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception?view=net-7.0)  |  Tempo must be non-negative and greater than 0.  |