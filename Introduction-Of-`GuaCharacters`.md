# `GuaCharacters` 简介

`YiJingFramework.EntityRelations.GuaCharacters` 命名空间主要提供卦到 unicode 字符的转换，举例而言（如果看不见注释中的字符，可能是编码或者字体的问题）：

```csharp
using YiJingFramework.EntityRelations.GuaCharacters;
using YiJingFramework.EntityRelations.GuaCharacters.Extensions;
using YiJingFramework.PrimitiveTypes;
using YiJingFramework.PrimitiveTypes.GuaWithFixedCount;

Console.OutputEncoding = System.Text.Encoding.Unicode;

Console.WriteLine(GuaWith1Line.Parse("1").ToUnicodeChar()); // ⚊
Console.WriteLine(GuaWith2Lines.Parse("11").ToUnicodeChar()); // ⚌
Console.WriteLine(GuaTrigram.Parse("111").ToUnicodeChar()); // ☰

var c = GuaHexagram.Parse("111111").ToUnicodeChar();
Console.WriteLine(c); // ䷀
_ = GuaFromCharacter.TryConvert(c, out Gua? result);
Console.WriteLine(result); // 111111
```
