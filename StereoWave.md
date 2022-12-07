# Class StereoWave
## Definition
**Namespace**: SoundMaker.Sounds  
**Assembly**: SoundMaker.dll    

The stereo wave.

```cs
public class StereoWave : IWave
```

### Inheritance
[Object](https://docs.microsoft.com/dotnet/api/system.object) -> StereoWave  

### Implements
* [[IWave]]

## Constructors
### StereoWave(IReadOnlyCollection&lt;ushort>, IReadOnlyCollection&lt;ushort>)
**Declaration**
```csharp
public StereoWave(IReadOnlyCollection<ushort> rightWave, IReadOnlyCollection<ushort> leftWave)
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  IReadOnlyCollection&lt;ushort>  |  The wave of right.  |
|  IReadOnlyCollection&lt;ushort>  |  The wave of left. |

## Properties
### Volume
**Declaration**
```csharp
public int Volume { get; private set; }
```
**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  int  |  Volume of mixed wave.(0 ~ 100)  |

### [Obsolete]Length
**Declaration**
```csharp
[Obsolete]
public int Length
```
**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  int  |  Length of wave at initialization.  |

## Methods
### ChangeVolume(int, SoundDirectionType)
**Declaration**
```csharp
public void ChangeVolume(int volume, SoundDirectionType channelType)
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  int  |  Volume of mixed wave.(0 ~ 100)  |
|  [[SoundDirectionType]]  |  The type which is expressed direction of the sound.  |

### Append(StereoWave)
Append the deferent StereoWave.  
**Declaration**
```csharp
public void Append(StereoWave wave)
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  StereoWave  |  The deferent wave.  |

### GetBytes(BitRateType)
**Declaration**
```csharp
public byte[] GetBytes(BitRateType bitRate)
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  [[Sounds.BitRateType]]  |    |

**Returns**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  byte[] |  The array of bytes of the wave data.  |

### GetRightWave()
**Declaration**
```csharp
public ushort[] GetRightWave()
```

**Returns**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  ushort[]  |  The wave on the right.  |

### GetLeftWave()
**Declaration**
```csharp
public ushort[] GetLeftWave()
```

**Returns**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  ushort[]  |  The wave on the left.  |

### GetLengthOfBytes(BitRateType)
Get length of bytes of wave data.   
**Declaration**
```csharp
public int GetLengthOfBytes(BitRateType bitRate)
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  [[Sounds.BitRateType]]  |    |

**Returns**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  int  |  Length of bytes of wave data.  |