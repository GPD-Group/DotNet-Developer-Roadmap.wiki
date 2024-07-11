# Out Keyword
The "out" keyword is used for passing arguments to methods as a reference type. Similar to the the ref keyword but the main difference is that the ref keyword needs the variable to be initialized before it is passed to the method. The out keyword does not require that the variables be initialized before it is passed to the method.

The out keyword is often used when a method returns multiple values. This is because of the nature of references. The values may change inside the method they are being used.

The out keyword is often used in the Try-pattern. In this pattern, a method returns a bool indicating success or failure and the out variable provides the result of the methods success.
An example of this,
```cs
static void Main(string[] args)
        {
            WriteLine("Please enter your age");
            bool isValid = int.TryParse(ReadLine(), out int age);
            string message = isValid ? $"You are {age} Years old" : "Please enter valid age";
            WriteLine(message);
            ReadKey();
        }
```
Output
```
Please enter your age
28
You are 28 years old
```

The out keyword is not allowed in asynchronous methods or in iterator methods.
Properties cannot be passed as out parameters because they are not variables.

There can be more than one out parameter in a method. Method overloading can also be done using out parameters.

Example
```cs
MyMethod(out string myString);
```

```cs
using System;
 
class GFG {
 
    // Main method
    static public void Main()
    {
 
        // Declaring variable
        // without assigning value
        int i;
 
        // Pass variable i to the method
        // using out keyword
        Addition(out i);
        
        // Display the value i
        Console.WriteLine("The addition of the value is: {0}", i);
    }
 
    // Method in which out parameter is passed
    // and this method returns the value of 
    // the passed parameter
    public static void Addition(out int i)
    {
        i = 30;
        i += i;
    }
}
```
or you could rewrite the above code snippit as
```cs
using System;
 
class GFG {
 
    // Main method
    static public void Main()
    {
        Addition(out int i);
 
        // Display the value i
        Console.WriteLine("The addition of the value is: {0}", i);
    }
 
    // Method in which out parameter is passed
    // and this method returns the value of 
    // the passed parameter
    public static void Addition(out int i)
    {
        i = 30;
        i += i;
    }
}
```
```
Output: The addition of the value is: 60
```

Example of using multiple out keyword parameters
```cs
using System;
 
class GFG
{
 
    // Main method
    static public void Main()
    {
 
        // In-line declaring variables
        // without assigning values
        // Passing multiple variable to 
        // the method using out keyword
        Area(out int length, out int width, out int Rarea);
 
        // Display the value length, width, and Rarea
        System.Console.WriteLine("Length of the rectangle is: "+ length);
        System.Console.WriteLine("Width of the rectangle is: "+ width);
        System.Console.WriteLine("Area of the rectangle is: "+ Rarea);
        Console.ReadLine();
    }
 
    // Method in which out parameters are passed
    // and this method returns the values of 
    // the passed parameters
    public static void Area(out int p, out int q, out int Rarea)
    {
        p = 30;
        q = 40;
        Rarea = p * q;
    }
}
```