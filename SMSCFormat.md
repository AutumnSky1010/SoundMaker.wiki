# Static class SMSCFormat
## Definition
**Namespace**: SoundMaker.ScoreData.SMSC  
**Assembly**: SoundMaker.dll    

The SMSC (SoundMaker SCore) Format.  
Note that SMSC is intended for user-friendly notation of musical notation and is not designed to retain all information.  
[What is the SMSC format?](https://github.com/AutumnSky1010/SoundMaker/wiki/What-is-the-SMSC-format%3F)  

```cs
public static class SMSCFormat 
```

### Version
2.3.0 ~

### Inheritance
[Object](https://docs.microsoft.com/dotnet/api/system.object) -> SMSCFormat  

## Methods
### Read(string)
Reads SMSC data.  
**Declaration**
```csharp
public static SMSCReadResult Read(string data)
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  string  |  SMSC data.  |

**Returns**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  [[ SMSCReadResult ]]  | The read results.  |

### Serialize(IEnumerable<ISoundComponent>)
Outputs SMSC data.  
**Declaration**
```csharp
public static string Serialize(IEnumerable<ISoundComponent> components)
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  IEnumerable<[[ISoundComponent]]>  |  Sound components to write.  |

**Returns**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  string  |  SMSC data.  |