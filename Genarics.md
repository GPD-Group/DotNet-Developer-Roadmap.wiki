# What are Genarics? 

Genarics are a super useful "datatype" that act essentially as just a placeholder type until some variable with a properly defined data type is inserted in place of the parameter using T. Genarics let us cut down significantly on the use of overloaded operators. For example, let's say you have some user input but maybe aren't sure what the user might input but know they're constraints we'll say this is limited to only primitive data types. 

The following code will concatenate any two inputs off any data type

```cs
internal partial class Program
{
    private static T concatenate<T>(T first, T second)
    {

        dynamic a = first;
        dynamic b = second;
        return a + b;
    }
    

    private static void Main(string[] args)
    {
        Console.WriteLine("enter a param");
        var input = Console.ReadLine();
        Console.WriteLine("enter another param");
        var input2 = Console.ReadLine();

        Console.WriteLine(concatenate(input, input2));
    }
}
```

# Supplementarily resource(s)    

https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/generic-methods: I really recommend checking this out for a good code example 