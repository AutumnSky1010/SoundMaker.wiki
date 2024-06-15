# Class SMSCReadResult
## Definition
**Namespace**: SoundMaker.ScoreData.SMSC  
**Assembly**: SoundMaker.dll    

Result of reading SMSC data.   

```cs
public class SMSCReadResult
```

### Version
2.3.0 ~

### Inheritance
[Object](https://docs.microsoft.com/dotnet/api/system.object) -> SMSCReadReslt  

## Properties
### Errors
**Declaration**
```csharp
public IReadOnlyList<Error> Errors { get; }
```

**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  IReadOnlyList<[[Error]]>  |  Errors when reading SMSC.  |

### IsSuccess
**Declaration**
```csharp
public bool IsSuccess => Errors.Count is 0;
```
**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  bool  |  Whether the reading was successful.  |

## Methods
### TryGetValue(out IReadOnlyList<ISoundComponent>)
Returns whether the reading was successful and, if successful, returns the result. If it fails, an empty array will be in value.    
**Declaration**
```csharp
public bool TryGetValue(out IReadOnlyList<ISoundComponent> value)
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  IReadOnlyList<[[ISoundComponent]]> |  On success: result, On failure: empty array.  |

**Returns**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  bool  | On success: true, On failure: false.  |

### Unwrap()
Returns the result assuming the reading was successful. If it fails or empty, an empty array is returned.    
**Declaration**
```csharp
public IReadOnlyList<ISoundComponent> Unwrap()
```

**Returns**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  IEnumerable<[[ISoundComponent]]> |  On success: result, On failure: empty array  |