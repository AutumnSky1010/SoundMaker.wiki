# Kind of waves
## 言語(Language)
1) [日本語](#波形の種類)
2) [English](#Waves)  

## 波形の種類
SoundMakerで扱える音声波形の種類について紹介します。 
SoundMakerでは、サウンドコンポーネントを追加するチャンネルによって、音声波形の種類を変えることができます。  
では、実際にどのチャンネルを使えばよいのでしょうか。

```cs
int tempo = 150;
var soundFormat = new SoundFormat(
			SoundMaker.Sounds.SamplingFrequencyType.FourtyEightKHz, 
			SoundMaker.Sounds.BitRateType.SixteenBit, 
			SoundMaker.Sounds.ChannelType.Stereo);
```
このように`tempo`や[[SoundFormat]]を初期化していることとします。
   
### 矩形波 Square wave
<image src="https://user-images.githubusercontent.com/66455966/206898387-417d8b36-3ad4-40c8-932c-90b0fdebe53a.png" width=400 />
<image src="https://user-images.githubusercontent.com/66455966/206898408-f147a050-29c3-4973-b150-c196995f8b5c.png" width=400 />  
<image src="https://user-images.githubusercontent.com/66455966/206898418-c38508f6-8382-4041-a5d0-5c1a107f14ca.png" width=400 />  

```cs
var channel = new SquareSoundChannel(tempo, format, SquareWaveRatio.Point125, PanType.Both);
channel.Add(/*サウンドコンポーネントのインスタンス*/);
```
使うチャンネルは[[SquareSoundChannel]]クラスです。[[SquareWaveRatio]]列挙型を使って、デューティ比を指定します。

### 三角波 Triangle wave
<image src="https://user-images.githubusercontent.com/66455966/206898419-9670e4cc-7bc4-4a8c-8387-ffa6b37f2d28.png" width=400 />  

```cs
var channel = new TriangleSoundChannel(tempo, format, PanType.Both);
channel.Add(/*サウンドコンポーネントのインスタンス*/);
```
使うチャンネルは[[TriangleSoundChannel]]クラスです。

### 疑似三角波 Pseudo triangle wave
<image src="https://user-images.githubusercontent.com/66455966/206898421-db8a6921-afc3-4c87-b455-de3d15156b79.png" width=400 />  

```cs
var channel = new PseudoTriangleSoundChannel(tempo, format, PanType.Both);
channel.Add(/*サウンドコンポーネントのインスタンス*/);
```
使うチャンネルは[[PseudoTriangleSoundChannel]]クラスです。

### ロービットノイズ low bit noise wave
<image src="https://user-images.githubusercontent.com/66455966/206898420-fa9ef870-0041-462a-b6de-1c011a78518e.png" width=400 />

```cs
var channel = new LowBitNoiseSoundChannel(tempo, format, PanType.Both);
channel.Add(/*サウンドコンポーネントのインスタンス*/);
```
使うチャンネルは[[LowBitNoiseSoundChannel]]クラスです。

## 実際の音色(Youtube)
[![sound](https://user-images.githubusercontent.com/66455966/206898387-417d8b36-3ad4-40c8-932c-90b0fdebe53a.png)](https://youtu.be/IPHSB25rJfE)

## Waves
In this text, I introduce the types of sound waves. 
The type of waves can be changed depending on the channel to which the sound component is added.

```cs
int tempo = 150;
var soundFormat = new SoundFormat(
			SoundMaker.Sounds.SamplingFrequencyType.FourtyEightKHz, 
			SoundMaker.Sounds.BitRateType.SixteenBit, 
			SoundMaker.Sounds.ChannelType.Stereo);
```
when `tempo' and [[SoundFormat]] initialized.
  
### 矩形波 Square wave
<image src="https://user-images.githubusercontent.com/66455966/206898387-417d8b36-3ad4-40c8-932c-90b0fdebe53a.png" width=400 />
<image src="https://user-images.githubusercontent.com/66455966/206898408-f147a050-29c3-4973-b150-c196995f8b5c.png" width=400 />  
<image src="https://user-images.githubusercontent.com/66455966/206898418-c38508f6-8382-4041-a5d0-5c1a107f14ca.png" width=400 />  

```cs
var channel = new SquareSoundChannel(tempo, format, SquareWaveRatio.Point125, PanType.Both);
channel.Add(/*instance of sound component*/);
```
Use class [[SquareSoundChannel]]. Set duty cycle by using [[SquareWaveRatio]].

### 三角波 Triangle wave
<image src="https://user-images.githubusercontent.com/66455966/206898419-9670e4cc-7bc4-4a8c-8387-ffa6b37f2d28.png" width=400 />  

```cs
var channel = new TriangleSoundChannel(tempo, format, PanType.Both);
channel.Add(/*instance of sound component*/);
```
Use class [[TriangleSoundChannel]].

### 疑似三角波 Pseudo triangle wave
<image src="https://user-images.githubusercontent.com/66455966/206898421-db8a6921-afc3-4c87-b455-de3d15156b79.png" width=400 />  

```cs
var channel = new PseudoTriangleSoundChannel(tempo, format, PanType.Both);
channel.Add(/*instance of sound component*/);
```
Use class [[PseudoTriangleSoundChannel]].

### ロービットノイズ low bit noise wave
<image src="https://user-images.githubusercontent.com/66455966/206898420-fa9ef870-0041-462a-b6de-1c011a78518e.png" width=400 />

```cs
var channel = new LowBitNoiseSoundChannel(tempo, format, PanType.Both);
channel.Add(/*instance of sound component*/);
```
Use class [[LowBitNoiseSoundChannel]].

## 実際の音色(Youtube)
[![sound](https://user-images.githubusercontent.com/66455966/206898387-417d8b36-3ad4-40c8-932c-90b0fdebe53a.png)](https://youtu.be/IPHSB25rJfE)