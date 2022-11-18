# Interface IChunk
## Definition
**Namespace**: SoundMaker.WaveFile  
**Assembly**: SoundMaker.dll  

Interface for riff format chunks.

```cs
public interface IChunk
```

## Methods
### GetBytes()
Get array of this chunk.  
**Declaration**
```csharp
byte[] GetBytes();
```

**Returns**  
|  Type  |  Desctiption  |
| ---- | ---- |
|  byte[]  |  Array of this chunk to write to the .wav file.  |