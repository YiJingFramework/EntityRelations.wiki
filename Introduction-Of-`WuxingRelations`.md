# `WuxingRelations` 简介

`YiJingFramework.EntityRelations.WuxingRelations` 命名空间主要五行生克关系，举例而言：

```csharp
using YiJingFramework.EntityRelations.WuxingRelations;
using YiJingFramework.EntityRelations.WuxingRelations.Extensions;
using YiJingFramework.PrimitiveTypes;

var wood = Wuxing.Wood;
var metal = Wuxing.Metal;
var s = $"For {wood}, {metal} is the Wuxing that {wood.GetRelation(metal)}.";
Console.WriteLine(s); // For Wood, Metal is the Wuxing that OvercomingMe.

var overcomingMe = WuxingRelation.OvercomingMe;
s = $"For {wood}, the Wuxing that {overcomingMe} is {wood.GetWuxing(overcomingMe)}.";
Console.WriteLine(s); // For Wood, the Wuxing that OvercomingMe is Metal.
```

由于 `WuxingRelation` 是一个枚举类型，它没法重写 `ToString` 。而专门添加转换中文的扩展方法又感觉有些过于特殊化。关于这个问题，可以使用此包中的 [`EntityStrings`](./Introduction-Of-EntityStrings) 来尝试解决，如：

```csharp
using YiJingFramework.EntityRelations.EntityStrings.Conversions;
using YiJingFramework.EntityRelations.EntityStrings.Extensions;
using YiJingFramework.EntityRelations.WuxingRelations.Extensions;
using YiJingFramework.PrimitiveTypes;

var toLiuqin = WuxingRelationToStringConversions.Liuqin;
var wood = Wuxing.Wood;
var metal = Wuxing.Metal;
var s = $"{metal:C}为{wood:C}之{wood.GetRelation(metal).ToString(toLiuqin)}";
Console.WriteLine(s); // 金为木之官鬼
```

另外，虽然五行生克关系一般没有其他取法，但还是把结果列在此处：

||木|火|土|金|水|
|:-:|:-:|:-:|:-:|:-:|:-:|
|同我|木|火|土|金|水|
|生我|水|木|火|土|金|
|我生|火|土|金|水|木|
|克我|金|水|木|火|土|
|我克|土|金|水|木|火|