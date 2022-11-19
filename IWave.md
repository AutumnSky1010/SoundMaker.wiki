# Interface IWave
## Definition
**Namespace**: SoundMaker.Sounds  
**Assembly**: SoundMaker.dll    

The interface for wave classes.

```cs
public interface IWave
```

## Properties
### Volume
**Declaration**
```csharp
int Volume { get; }
```
**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  int  |  Volume of mixed wave.(0 ~ 100)  |

### Length
**Declaration**
```csharp
int Length { get; }
```
**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  int  |  Length of wave at initialization. If stereo wave, return the longer length in the array at initialization.  |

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