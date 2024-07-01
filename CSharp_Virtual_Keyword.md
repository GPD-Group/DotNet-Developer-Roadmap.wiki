# Virtual Members  

The virtual keyword allows for polymorphism a standard feature across Object Oriented Programming (OOP) languages. Using the virtual keyword allows for base class declaration of a method, property, indexer, or event to be cowritten in any of it's derived classes.

In the example we can see the virtual make sound method and virtual string variable "Title" be overwritten in two different derived classes

```cs
//Public base class
public class Animal
{
    public string name { get; set; } = string.Empty;
    
    public int age { get; set; }

    internal protected string species = string.Empty;

    //this constructor can only be used to instanciate animal objects within the same assembly
    internal Animal() { }

    internal Animal(string name, int age) 
    {
        this.name = name;
        this.age = age;
    }


    public virtual string? title {get; set;}
    public virtual void makeNoise()
    {
        Console.WriteLine("");
    }

  
};

/*Internal base class derived from "animal"
 *Both derived classees use all 3 inhertied vars to be constructed 
*/

internal class Cat : Animal
{
    internal Cat(string name, int age)
    {
        this.name = name;
        this.age = age;
        this.species = "Feline";
        this._title = "cat";
    }

    private string? _title;

    public override string? title
    {
        get { return _title; }
    }
    public override void makeNoise()
    {
        Console.WriteLine("Meow!");
    }
};


public class Dog : Animal
{
    private string breed = string.Empty;
    internal Cat? cat { get; set; }

    public Dog(string name, int age, string breed)
    {
        this.name = name;
        this.age = age;
        this.species = "canine";
        this._title = "Dog";
    }

    private string? _title;

    public override string? title
    {
        get { return _title; }
    }
    public override void makeNoise()
    {
        Console.WriteLine("Woof!");
    }
```
The main purpose for the use of polymorphism is so keep naming convention and a clean Hierarchy with the option for modifying what you need to be specific to what the member represents in the derived class or classes. 


# Supplementary Resource(s)

https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/virtual for mor examples check out the MS documentation 