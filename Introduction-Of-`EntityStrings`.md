# `EntityStrings` 简介

`YiJingFramework.EntityRelations.EntityStrings` 命名空间主要提供易学实体到字符串的转换，举例而言：

```csharp
using YiJingFramework.EntityRelations.EntityStrings.Conversions;
using YiJingFramework.EntityRelations.EntityStrings.Extensions;
using YiJingFramework.EntityRelations.WuxingRelations;
using YiJingFramework.PrimitiveTypes;

var toShengxiao = DizhiToStringConversions.Shengxiao;
Tiangan yearGan = Tiangan.Gui;
Dizhi yearZhi = Dizhi.Mao;
var s = $"{yearGan:C}{yearZhi:C}{yearZhi.ToString(toShengxiao)}年";
Console.WriteLine(s); // 癸卯兔年

var toChinese = WuxingRelationToStringConversions.InChinese;
var toLiuqin = WuxingRelationToStringConversions.Liuqin;
WuxingRelation relation = WuxingRelation.ShengsMe;
s = $"{relation.ToString(toChinese)}为{relation.ToString(toLiuqin)}";
Console.WriteLine(s); // 生我者为父母
```

实际上，直接调用 `toShengxiao(yearZhi)` 也有一样的效果，只是写成 `ToString` 的形式更加好看一些。此外，也支持自己定义转换：

```csharp
using YiJingFramework.EntityRelations.EntityStrings;
using YiJingFramework.EntityRelations.EntityStrings.Extensions;

EntityToStringConversion<object> myConversation = (object x) => $"{x.GetType().Name}[{x}]";
Console.WriteLine("Hello World".ToString(myConversation)); // String[Hello World]
Console.WriteLine(23.ToString(myConversation)); // Int32[23]
```
