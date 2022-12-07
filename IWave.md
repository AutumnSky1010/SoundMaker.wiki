# Interface IWave
## Definition
**Namespace**: SoundMaker.Sounds  
**Assembly**: SoundMaker.dll    

The interface for wave classes.

```cs
public interface IWave
```

## Properties
### [Obsolete]Volume
**Declaration**
```csharp
[Obsolete]
int Volume { get; }
```
**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  int  |  Volume of mixed wave.(0 ~ 100)  |

### [Obsolete]Length
**Declaration**
```csharp
[Obsolete]
int Length
```
**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  int  |  if stereo wave, return the longer length in the array at initialization.  |

## Methods
### GetBytes(BitRateType)
Get the array of bytes of the wave data.  
**Declaration**
```csharp
byte[] GetBytes(BitRateType bitRate);
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  [[Sounds.BitRateType]]  |    |

**Returns**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  byte[]  |  The array of bytes of the wave data.  |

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