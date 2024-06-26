Multithreading is a way of running multiple processes asynchronously. This is beneficial if you want two or more lines of code to be executing at the same time, for example. This concept is used in most types of programming applications, whether that is a desktop app, web app, script, etc. To see an example of threading in action, if you hit Ctrl-Shift-Esc to open Task Manager, then click Performance, then CPU, you can see how many active threads are being used on your machine right now. Those are all different processes running at the same time in the background. Below is an example of a method being put into its own thread to run alongside the main thread:

```cs
using System;
using System.Threading;
 
class Program
{
    static void Main()
    {
        // create a new thread
        Thread t = new Thread(Worker);
 
        // start the thread
        t.Start();
 
        // do some other work in the main thread
        for (int i = 0; i < 10; i++)
        {
            Console.WriteLine("Main thread doing some work");
            Thread.Sleep(100);
        }
 
        // wait for the worker thread to complete
        t.Join();
 
        Console.WriteLine("Done");
    }
 
    static void Worker()
    {
        for (int i = 0; i < 10; i++)
        {
            Console.WriteLine("Worker thread doing some work");
            Thread.Sleep(100);
        }
    }
}

```


With the result being:

```
Main thread doing some work
Worker thread doing some work
Main thread doing some work
Worker thread doing some work
Worker thread doing some work
Main thread doing some work
Main thread doing some work
Worker thread doing some work
Main thread doing some work
Worker thread doing some work
Main thread doing some work
Worker thread doing some work
Main thread doing some work
Worker thread doing some work
Main thread doing some work
Worker thread doing some work
Worker thread doing some work
Main thread doing some work
Worker thread doing some work
Main thread doing some work
Done

```