You can find all the codes in the project `Example`.

# used namespaces
```csharp
using System;
using System.Text;
using YiJingFramework.Core;

using YiJingFramework.Painting.Presenting;
```

# to convert to characters and back
```csharp
Console.OutputEncoding = Encoding.Unicode;
Painting yang = new Painting(
    LineAttribute.Yang); // 阳
Painting shaoYin = new Painting(
    LineAttribute.Yang, LineAttribute.Yin); // 少阴
Painting li = new Painting(
    LineAttribute.Yang, LineAttribute.Yin, LineAttribute.Yang); // 离
Painting qian = new Painting(
    LineAttribute.Yin, LineAttribute.Yin, LineAttribute.Yang,
    LineAttribute.Yin, LineAttribute.Yin, LineAttribute.Yin); // 谦
Console.Write($"{yang}-{shaoYin}-{li}-{qian} ");
var characterConverter = new CharacterConverter();
char characterOfQian = characterConverter.ConvertTo(qian);
Console.Write($"{characterConverter.ConvertTo(yang)}-" +
    $"{characterConverter.ConvertTo(shaoYin)}-" +
    $"{characterConverter.ConvertTo(li)}-" +
    $"{characterOfQian} ");
_ = characterConverter.TryConvertFrom(characterOfQian, out Painting result);
Console.WriteLine(result);
Console.WriteLine();
// Output: 1-10-101-001000 ⚊-⚍-☲-䷎ 001000
```

# to convert to string
```csharp
StringConverter stringConverter = new StringConverter(
    "-----", "-- --", Environment.NewLine);
Console.WriteLine(stringConverter.ConvertTo(qian));
Console.WriteLine();
/*
 * Outputs:
 * -- --
 * -- --
 * -- --
 * -----
 * -- --
 * -- --
 */
```
