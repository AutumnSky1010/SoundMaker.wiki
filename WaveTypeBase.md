# Abstract class WaveTypeBase
## Definition
**Namespace**: SoundMaker.Sounds.WaveTypes  
**Assembly**: SoundMaker.dll    

Provides a base class for a basic wave type to inherit from.

```cs
public abstract class BasicSoundComponentBase : ISoundComponent
```

### Inheritance
[Object](https://docs.microsoft.com/dotnet/api/system.object) -> BasicSoundComponentBase  

## Methods
### GenerateWave(SoundFormat, int, int, int, double)
**Declaration**
```csharp
public abstract ushort[] GenerateWave(SoundFormat format, int tempo, int length, int volume, double hertz);
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  [[SoundFormat]]  |  The format of the sound.  |
|  int  |  Quarter note/rest per minute.  |
|  int  |  Length of the array.  |
|  int  |  Volume.(0 ~ 100)  |
|  double  |  Hertz of the sound.  |

**Returns**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  ushort[]  |  The array of wave data.  |