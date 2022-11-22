# Struct SoundFormat
## Definition
**Namespace**: SoundMaker.Sounds  
**Assembly**: SoundMaker.dll    

Format of the sound.

```cs
public struct SoundFormat
```

### Inheritance
[Object](https://docs.microsoft.com/dotnet/api/system.object) -> SoundFormat  

## Constructors
### SoundFormat(SamplingFrequencyType, BitRateType, ChannelType)
**Declaration**
```csharp
public SoundFormat(SamplingFrequencyType samplingFrequency, BitRateType bitRate, ChannelType channel)
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  [[Sounds.SamplingFrequencyType]]  |  The type which is expressed sampling frequency of the sound.  |
|  [[Sounds.BitRateType]]  |  The type which is expressed bit rate of the sound.  |
|  [[Sounds.ChannelType]]  |  The type which is expressed channels count of the sound.  |

## Properties
### Channel
**Declaration**
```csharp
public ChannelType Channel { get; }
```
**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  [[Sounds.ChannelType]]  |  The type which is expressed channels count of the sound.  |

### SamplingFrequency
**Declaration**
```csharp
public SamplingFrequencyType SamplingFrequency { get; }
```
**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  [[Sounds.SamplingFrequencyType]]  |  The type which is expressed sampling frequency of the sound.  |

### BitRate
**Declaration**
```csharp
public BitRateType BitRate { get; }
```
**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  [[Sounds.BitRateType]]  |  The type which is expressed bit rate of the sound.  |