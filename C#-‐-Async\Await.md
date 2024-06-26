**What is it?**
1. **Async**- keyword that signifies a method, llamda expression, or anonymous  method is asynchronous. 
https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/async
2. **Await**- operator that signifies an asynchronous wait. Can only be used in the above scenarios (Async method, llamda expression or anonymous method). 
https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/await

3. **A deeper look into what async/await is and why it is useful**.
  * The support for async/await has been around for over 10 years (As of 2024).
  * The use of async/await allows for a long running process to wait without blocking the calling thread.
  * As of .Net 4 the way to handle this, as is, to the time of writing, is the use of System.Threading.Task namespace and Task or Task<TResult>.
  * You typically use async/await with CPU bound operations or Input/Output.
  * The thread that processes an async operation may or may not be the current thread.
  * The use of Task.Run will cause the work to be delegated to a threadpool thread.
  * When await is encountered in an async method, the work is paused until the task result is returned, the calling thread returns, and then the same thread or different thread will continue execution after the asynchronous wait. This is why it is considered non-blocking.
 
**Example of Synchronous method and it’s asynchronous counterpart**:
  
```cs
// Synchronously copy all data from source to destination.
public void CopyStreamToStream(Stream source, Stream destination)
{
    var buffer = new byte[0x1000];
    int numRead;
    while ((numRead = source.Read(buffer, 0, buffer.Length)) != 0)
    {
        destination.Write(buffer, 0, numRead);
    }
}
// Asynchronously copy all data from source to destination.
public async Task CopyStreamToStreamAsync(Stream source, Stream destination)
{
    var buffer = new byte[0x1000];
    int numRead;
    while ((numRead = await source.ReadAsync(buffer, 0, buffer.Length)) != 0)
    {
        await destination.WriteAsync(buffer, 0, numRead);
    }
}
```

**Source code taken from**: https://devblogs.microsoft.com/dotnet/how-async-await-really-works/

**More Detailed Information**:

1. https://blog.ndepend.com/c-async-await-explained/
2. https://devblogs.microsoft.com/dotnet/how-async-await-really-works/



