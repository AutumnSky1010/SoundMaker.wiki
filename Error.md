# Record class Error
## Definition
**Namespace**: SoundMaker.ScoreData.SMSC  
**Assembly**: SoundMaker.dll    

Error of reading SMSC data.   

```cs
public record Error
```

### Version
2.3.0 ~

### Inheritance
[Object](https://docs.microsoft.com/dotnet/api/system.object) -> Error  

## Properties
### Type 
**Declaration**
```csharp
public SMSCReadErrorType Type { get; }
```

**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  [[SMSCReadErrorType]]  |  Type of errors.  |

### Literal
**Declaration**
```csharp
public string Literal { get; }
```

**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  string  |  String of error location.  |

### LineNumber
**Declaration**
```csharp
public int LineNumber { get; }
```

**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  int  |  Line number of error.  |
