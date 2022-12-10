# Class Tie
## Definition
**Namespace**: SoundMaker.Sounds.Score  
**Assembly**: SoundMaker.dll    

Tie is joined two notes of same scale.  

```cs
public class Tie : ISoundComponent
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

### Tie(Note, IReadOnlyCollection&lt;Note>)
**Declaration**
```csharp
public Tie(Note baseNote, IReadOnlyCollection<Note> additionalNotes)
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  [[Note]]  |  The based note.  |
|  IReadOnlyCollection&lt;[[Note]]>  |  Additional notes.  |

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

### Count
**Declaration**
```csharp
public int Count { get; }
```
**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  int  |  Count of additional notes and the base note.  |

### AdditionalNotes
**Declaration**
```csharp
public IReadOnlyCollection<Note> AdditionalNotes { get; }
```
**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  IReadOnlyCollection&lt;[[Note]]>  |  Additional notes.  |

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

**Exceptions**
|  Exception  |  Desctiption  |
| ---- | ---- |
|  [ArgumentOutOfRangeException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception?view=net-7.0)  |  Tempo must be non-negative and greater than 0.  |
|  [ArgumentOutOfRangeException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception?view=net-7.0)  |  Length must be non-negative.  |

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