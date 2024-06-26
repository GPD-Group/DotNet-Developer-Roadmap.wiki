**What is it?**
    1. Can be used to import a namespace
    2. Can be used as a statement to dispose of an object that implements IDisposable.

**Example code:**
```cs
    //import a namespace
    using System.IO;
    //a using statement to dispose of an object
    using(var ms = new MemoryStream())
    {
        //Some code
    }
    //More code, at this point, ms has been disposed
```
**What is IDisposable?**

  “The primary use of the [IDisposable](https://learn.microsoft.com/en-us/dotnet/api/system.idisposable) interface is to release unmanaged resources.
The garbage collector automatically releases the memory allocated to a managed object when that object is no longer used. However, it's not possible
to predict when garbage collection will occur. Furthermore, the garbage collector has no knowledge of unmanaged resources such as window handles, or
open files and streams.” - https://learn.microsoft.com/en-us/dotnet/fundamentals/runtime-libraries/system-idisposable

**When to use it?**
  1. When you are importing a namespace
  2. When you are working with an object that implements IDisposable
