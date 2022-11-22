# Class StereoMixer
## Definition
**Namespace**: SoundMaker.Sounds  
**Assembly**: SoundMaker.dll    

Mix waves to stereo wave.

```cs
public class StereoMixer : MixerBase
```

### Inheritance
[Object](https://docs.microsoft.com/dotnet/api/system.object) -> [[MixerBase]] -> StereoMixer  

## Constructors
### StereoMixer(IReadOnlyList&lt;ISoundChannel>)
**Declaration**
```csharp
 public StereoMixer(IReadOnlyList<ISoundChannel> channels)
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  IReadOnlyList&lt;[[ISoundChannel]]>  |  The channels that is target of mixing.  |

## Methods
### Mix()
**Declaration**
```csharp
public StereoWave Mix()
```

**Returns**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  StereoWave  |  The mixed wave of stereo.  |