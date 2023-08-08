# WuxingRelations

## Use Cases

```csharp
using YiJingFramework.EntityRelations.EntityStrings.Conversions;
using YiJingFramework.EntityRelations.EntityStrings.Extensions;
using YiJingFramework.EntityRelations.WuxingRelations;
using YiJingFramework.EntityRelations.WuxingRelations.Extensions;
using YiJingFramework.PrimitiveTypes;

var wood = Wuxing.Wood;
var metal = Wuxing.Metal;
var relationship = WuxingRelation.OvercomingMe;

Console.WriteLine(
    $"For {wood}, " +
    $"{metal} is the Wuxing that {wood.GetRelation(metal)}.");

Console.WriteLine(
    $"For {wood}, " +
    $"the Wuxing that {relationship} is {wood.GetWuxing(relationship)}.");

var conversion = WuxingRelationToStringConversions.LiuqinInEnglish;
Console.WriteLine($"{relationship.ToString(conversion)} of {wood} is {metal}.");

Console.WriteLine();
// Outputs:
// For Wood, Metal is the Wuxing that OvercomingMe.
// For Wood, the Wuxing that OvercomingMe is Metal.
// Superior&Spirit of Wood is Metal.
```

## Result Table

|关系|木|火|土|金|水|
|:-:|:-:|:-:|:-:|:-:|:-:|
|同我|木|火|土|金|水|
|生我|水|木|火|土|金|
|我生|火|土|金|水|木|
|克我|金|水|木|火|土|
|我克|土|金|水|木|火|

|Relationship|Wood|Fire|Earth|Metal|Water|
|:-:|:-:|:-:|:-:|:-:|:-:|
|SameAsMe|Wood|Fire|Earth|Metal|Water|
|GeneratingMe|Water|Wood|Fire|Earth|Metal|
|GeneratedByMe|Fire|Earth|Metal|Water|Wood|
|OvercomingMe|Metal|Water|Wood|Fire|Earth|
|OvercameByMe|Earth|Metal|Water|Wood|Fire|
