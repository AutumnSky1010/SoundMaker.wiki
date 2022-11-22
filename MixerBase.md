# Abstract class MixerBase
## Definition
**Namespace**: SoundMaker.Sounds  
**Assembly**: SoundMaker.dll    

Provides a base class for a mixer to inherit from. 

```cs
public abstract class MixerBase
```

### Inheritance
[Object](https://docs.microsoft.com/dotnet/api/system.object) -> MixerBase  

## Constructors
### MixerBase(IReadOnlyList&lt;ISoundChannel>)
**Declaration**
```csharp
public MixerBase(IReadOnlyList<ISoundChannel> channels)
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  IReadOnlyList&lt;[[ISoundChannel]]>  |  The channels that is target of mixing.  |