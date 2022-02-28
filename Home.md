## How to use

#### Add package
```
dotnet add package MeControla.Core
```

#### Add reference
```csharp
using MeControla.Core.Extensions;
using System;

public class MyClass
{
    public void MyMethod()
    {
        DateTime.Now.GetWeekOfYear();
    }
}
```