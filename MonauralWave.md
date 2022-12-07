# Class MonauralWave
## Definition
**Namespace**: SoundMaker.Sounds  
**Assembly**: SoundMaker.dll    

The monaural wave.

```cs
public class MonauralWave : IWave 
```

### Inheritance
[Object](https://docs.microsoft.com/dotnet/api/system.object) -> MonauralWave  

### Implements
* IWave

## Constructors
### MonauralWave(IReadOnlyCollection&lt;ushort>)
**Declaration**
```csharp
public MonauralWave(IReadOnlyCollection<ushort> wave)
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  IReadOnlyCollection&lt;ushort>  |  The collection of wave data.  |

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
### ChangeVolume(int)
**Declaration**
```csharp
public void ChangeVolume(int volume)
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  int  |  Volume of mixed wave.(0 ~ 100)  |

### Append(MonauralWave)
Append the deferent MonauralWave.  
**Declaration**
```csharp
public void Append(MonauralWave wave)
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  MonauralWave  |  The deferent wave.  |

### GetBytes(BitRateType)
Get the array of bytes of the wave data.  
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
|  byte[]  |  The array of bytes of the wave data.  |

### GetWave()
Get the wave.  
**Declaration**
```csharp
public ushort[] GetWave()
```

**Returns**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  ushort[]  |  The wave.  |

### GetLengthOfBytes(BitRateType)
Get length of bytes of wave data.   
**Declaration**
```csharp
int GetLengthOfBytes(BitRateType bitRate);
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  [[Sounds.BitRateType]]  |    |

**Returns**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  int  |  Length of bytes of wave data.  |