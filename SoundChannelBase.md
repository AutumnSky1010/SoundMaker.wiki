# Abstract class SoundChannelBase
## Definition
**Namespace**: SoundMaker.Sounds.SoundChannels  
**Assembly**: SoundMaker.dll    

Provides a base class for a sound channel to inherit from.

```cs
public abstract class SoundChannelBase : ISoundChannel
```

### Inheritance
[Object](https://docs.microsoft.com/dotnet/api/system.object) -> SoundChannelBase  

### Implements
* [[ISoundChannel]]
* Ver 2.2.0 ~ [IEnumerable\<ISoundComponent\>](https://learn.microsoft.com/ja-jp/dotnet/api/system.collections.generic.ienumerable-1)

## Constructors
### SoundChannelBase(int, SoundFormat, PanType, int)
**Declaration**
```csharp
public SoundChannelBase(int tempo, SoundFormat format, PanType panType, int capacity)
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  int  |  Quarter note/rest per minute.  |
|  [[SoundFormat]]  |  Format of the sound.  |
|  [[PanType]]  |  Direction of hearing.  |
|  int  |  The total number of sound components the internal data structure can hold without resizing.  |

**Exceptions**
|  Exception  |  Desctiption  |
| ---- | ---- |
|  [ArgumentOutOfRangeException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception?view=net-7.0)  |  Tempo must be non-negative and greater than 0.  |
|  [ArgumentOutOfRangeException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception?view=net-7.0)  |  Index must be non-negative and greater than 0.  |

### SoundChannelBase(int, SoundFormat, PanType)
**Declaration**
```csharp
public SoundChannelBase(int tempo, SoundFormat format, PanType panType)
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  int  |  Quarter note/rest per minute.  |
|  [[SoundFormat]]  |  Format of the sound.  |
|  [[PanType]]  |  Direction of hearing.  |

**Exceptions**
|  Exception  |  Desctiption  |
| ---- | ---- |
|  [ArgumentOutOfRangeException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception?view=net-7.0)  |  Tempo must be non-negative and greater than 0.  |

## Properties
### Item
**Declaration**
```csharp
ISoundComponent this[int index] { get; }
```
**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  int  |  Index of sound components.  |

**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  [[ISoundComponent]]  |  The sound component at index.  |

**Exceptions**
|  Exception  |  Desctiption  |
| ---- | ---- |
|  [IndexOutOfRangeException](https://learn.microsoft.com/en-us/dotnet/api/system.indexoutofrangeexception?view=net-7.0)  |  index is less than 0 or index is equal to or greater than Count.  |

### Capacity
**Declaration**
```csharp
public int Capacity { get; }
```
**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  int  |  The total number of sound components the internal data structure can hold without resizing.  |

### ComponentCount
**Declaration**
```csharp
public int ComponentCount { get; }
```
**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  int  |  Count of sound components.  |

### WaveArrayLength
**Declaration**
```csharp
public int WaveArrayLength { get; }
```
**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  int  |  Length of wave data.  |

### Tempo
**Declaration**
```csharp
public int Tempo { get; }
```
**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  int  |  Quarter note/rest per minute.  |

### Format
**Declaration**
```csharp
SoundFormat Format { get; }
```
**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  [[SoundFormat]]  |  Format of the sound.  |

### PanType
**Declaration**
```csharp
PanType PanType { get; }
```
**Property Value**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  [[PanType]]  |  Direction of hearing.  |

## Methods
### GenerateWave()
**Declaration**
```csharp
public abstract ushort[] GenerateWave();
```

**Returns**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  ushort[]  |  The array of wave data.  |

### Add(ISoundComponent)
**Declaration**
```csharp
public void Add(ISoundComponent components);
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  [[ISoundComponent]]  |  The sound component to be added to this.  |

### RemoveAt(int)
**Declaration**
```csharp
public void RemoveAt(int index);
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  int  |  The index of the sound component to remove.  |

**Exceptions**
|  Exception  |  Desctiption  |
| ---- | ---- |
|  [ArgumentOutOfRangeException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception?view=net-7.0)  |  index is less than 0 or index is equal to or greater than Count.  |

### Clear()
Removes all sound component from this.  
**Declaration**
```csharp
public void Clear();
```

### Import(IEnumerable<ISoundComponent>)
**Declaration**
```csharp
public void Import(IEnumerable<ISoundComponent> components)
```

**Version**
2.3.0 ~

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  IEnumerable<[[ISoundComponent]]>|  Sound components.  |