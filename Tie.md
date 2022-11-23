# Class Tie
## Definition
**Namespace**: SoundMaker.Sounds.Score  
**Assembly**: SoundMaker.dll    

Tie is joined two notes of same scale.  

```cs
public abstract class BasicSoundComponentBase : ISoundComponent
```

### Inheritance
[Object](https://docs.microsoft.com/dotnet/api/system.object) -> Tie

### Implements
* [[ISoundComponent]]

## Constructors
### Tie(Note, LengthType, bool)
**Declaration**
```csharp
public Tie(Note baseNote, LengthType additionalLength, bool additionalIsDotted = false)
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  [[Note]]  |  The based note.  |
|  [[LengthType]]  |  Length of the additional note/rest. (ex. "quarter" note)  |
|  bool  |  Is the additional note/rest dotted.  |

## Properties
### BaseNote
**Declaration**
```csharp
public Note BaseNote { get; }
```
**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  [[Note]]  |  The based note.  |

### AdditionalLength
**Declaration**
```csharp
public LengthType AdditionalLength { get; }
```
**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  [[LengthType]]  |  Length of additional note. (ex. "quarter" note)  |

### AdditionalIsDotted
**Declaration**
```csharp
public bool AdditionalIsDotted { get; }
```
**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  bool  |  Is the additional note/rest dotted.  |

## Methods
### GenerateWave(SoundFormat, int, int, WaveTypeBase)
**Declaration**
```csharp
public ushort[] GenerateWave(SoundFormat format, int tempo, int length, WaveTypeBase waveType);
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
public ushort[] GenerateWave(SoundFormat format, int tempo, WaveTypeBase waveType);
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