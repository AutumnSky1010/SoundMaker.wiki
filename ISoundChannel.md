# Interface ISoundComponent
## Definition
**Namespace**: SoundMaker.Sounds.SoundChannels  
**Assembly**: SoundMaker.dll    

Interface for sound channel.

```cs
public interface ISoundChannel : IEnumerable<ISoundComponent>
```

### Implements
* Ver 2.2.0 ~ [IEnumerable\<ISoundComponent\>](https://learn.microsoft.com/ja-jp/dotnet/api/system.collections.generic.ienumerable-1)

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
|  [[ISoundComponent]]  |  Get sound component at index.  |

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
ushort[] GenerateWave();
```

**Returns**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  ushort[]  |  The array of wave data.  |

### Add(ISoundComponent)
**Declaration**
```csharp
void Add(ISoundComponent components);
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  [[ISoundComponent]]  |  The sound component to be added to this.  |

### RemoveAt(int)
**Declaration**
```csharp
void RemoveAt(int index);
```

**Parameters**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  int  |  The index of the sound component to remove.  |

### Clear()
Remove all sound component from this.  
**Declaration**
```csharp
void Clear();
```