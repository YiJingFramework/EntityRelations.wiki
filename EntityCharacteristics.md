# EntityCharacteristics

## Use Cases

```csharp
using System.Diagnostics.Metrics;
using YiJingFramework.EntityRelations.EntityCharacteristics.Extensions;
using YiJingFramework.PrimitiveTypes;
using YiJingFramework.PrimitiveTypes.GuaWithFixedCount;

var qian = GuaTrigram.Parse("111");
Console.WriteLine(qian.Yinyang());
Console.WriteLine(qian.Wuxing());
Console.WriteLine();
// Ouputs:
// Yang
// Metal

var zi = Dizhi.Zi;
Console.WriteLine(zi.Yinyang());
Console.WriteLine(zi.Wuxing());
Console.WriteLine();
// Ouputs:
// Yang
// Water

var jia = Tiangan.Yi;
Console.WriteLine(jia.Yinyang());
Console.WriteLine(jia.Wuxing());
Console.WriteLine();
// Ouputs:
// Yin
// Wood
```

## Result Tables

### For GuaTrigrams

|☷|☶|☵|☴|☳|☲|☱|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|阴|阳|阳|阴|阳|阴|阴|
|土|土|水|木|木|火|金|

|000|001|010|011|100|101|110|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|Yin|Yang|Yang|Yin|Yang|Yin|Yin|
|Earth|Earth|Water|Wood|Wood|Fire|Metal|


### For Tiangans

|甲|乙|丙|丁|戊|己|庚|辛|壬|癸|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|阳|阴|阳|阴|阳|阴|阳|阴|阳|阴|
|木|木|火|火|土|土|金|金|水|水|

|Jia|Yi|Bing|Ding|Wu|Ji|Geng|Xin|Ren|Gui|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|Yang|Yin|Yang|Yin|Yang|Yin|Yang|Yin|Yang|Yin|
|Wood|Wood|Fire|Fire|Earth|Earth|Metal|Metal|Water|Water|


### For Dizhis

|子|丑|寅|卯|辰|巳|午|未|申|酉|戌|亥|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|阳|阴|阳|阴|阳|阴|阳|阴|阳|阴|阳|阴|
|水|土|木|木|土|火|火|土|金|金|土|水|

|Zi|Chou|Yin|Mao|Chen|Si|Wu|Wei|Shen|You|Xu|Hai|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|Yang|Yin|Yang|Yin|Yang|Yin|Yang|Yin|Yang|Yin|Yang|Yin|
|Water|Earth|Wood|Wood|Earth|Fire|Fire|Earth|Metal|Metal|Earth|Water|
