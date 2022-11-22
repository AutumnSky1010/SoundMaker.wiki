# Class MonauralMixer
## Definition
**Namespace**: SoundMaker.Sounds  
**Assembly**: SoundMaker.dll    

Mix waves to monaural wave.

```cs
public class MonauralMixer : MixerBase
```

### Inheritance
[Object](https://docs.microsoft.com/dotnet/api/system.object) -> [[MixerBase]] -> MonauralMixer  

## Constructors
### MonauralMixer(IReadOnlyList&lt;ISoundChannel>)
**Declaration**
```csharp
 public MonauralMixer(IReadOnlyList<ISoundChannel> channels)
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  IReadOnlyList&lt;[[ISoundChannel]]>  |  The channels that is target of mixing.  |

## Methods
### Mix()
**Declaration**
```csharp
public MonauralWave Mix()
```

**Returns**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  MonauralWave  |  The mixed wave of monaural.  |