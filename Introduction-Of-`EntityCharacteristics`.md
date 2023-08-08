# `EntityCharacteristics` 简介

`YiJingFramework.EntityRelations.EntityCharacteristics` 命名空间主要提供易学实体的阴阳五行属性。目前包括八卦和干支的五行，举例而言：

```csharp
using YiJingFramework.EntityRelations.EntityCharacteristics.Extensions;
using YiJingFramework.PrimitiveTypes;
using YiJingFramework.PrimitiveTypes.GuaWithFixedCount;

var qian = GuaTrigram.Parse("111");
Console.WriteLine(qian.Yinyang()); // Yang
Console.WriteLine(qian.Wuxing()); // Metal

var zi = Dizhi.Zi;
Console.WriteLine(zi.Yinyang()); // Yang
Console.WriteLine(zi.Wuxing()); // Water

var jia = Tiangan.Yi;
Console.WriteLine(jia.Yinyang()); // Yin
Console.WriteLine(jia.Wuxing()); // Wood
```

其中，关于八卦会返回如下结果：

||000|001|010|011|100|101|110|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|阴阳|阴|阳|阳|阴|阳|阴|阴|
|五行|土|土|水|木|木|火|金|

关于天干会返回如下结果：

||甲|乙|丙|丁|戊|己|庚|辛|壬|癸|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|阴阳|阳|阴|阳|阴|阳|阴|阳|阴|阳|阴|
|五行|木|木|火|火|土|土|金|金|水|水|

关于地支会返回如下结果：

||子|丑|寅|卯|辰|巳|午|未|申|酉|戌|亥|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|阴阳|阳|阴|阳|阴|阳|阴|阳|阴|阳|阴|阳|阴|
|五行|水|土|木|木|土|火|火|土|金|金|土|水|

需要注意，其中地支的阴阳是相互间隔取的。部分情况下，可能使用的不是这一套阴阳。
