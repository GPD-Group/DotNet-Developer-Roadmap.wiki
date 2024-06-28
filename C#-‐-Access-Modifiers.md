## Members and Access Modifiers: 

Classes themselves & class members (the various variables and functions that belong to the class) have access modifiers which restrict the scopes that can use the classes and class members respectively.

Classes within a namespace can have two different types of access modifiers, public and internal. Public classes can be instantiated and used in any scope while internal classes are limited to the assembly in which they were defined. 

class members including nested classes and structs on the other hand have 6 different access modifiers; public, protected internal, protected, internal, private protected, or private.

### Inheritance:
To better understand access modifiers, it's important to establish what inheritance is and does as this is where these modifiers show their use cases. When a class inherits from another class that class receives the base classes members so long that they're not private. The class that inherits another class is called the child class, and the class being inherited is called the base class. Child classes can also be inherited creating a hierarchy. Now that we have established or reinforced what inheritance can do in C# lets further review how we can specify the scope of your class members by using access modifiers (check out the access modifiers page)

Notes: 
Inherited members can be hidden or overwritten using the new keyword with a child class member which has the same name.
C# classes can only Inherit one class
 
### Public: 
Can be accessed in any assembly [(More on assemblies here)](https://learn.microsoft.com/en-us/dotnet/standard/assembly/)

### Private:
Only code declared within the same class can use a private type or member

### Protected:
Any code in the class or the derived classes can access protected types or members.

### Private Protected:
Only code in the same assembly that's derived from this class can access private protected members. 

### Internal: 
Code in the same assembly can use an Internal type or member.

### Protected Internal:  
in the same assembly *or* in a derived class 

### File: 
Only allows code within the same file to access the class, variable, or functions. (Only in C# versions 11 or later) 

Keywords like const, static, and read only can also be appended to class member declarations to further restrict and add to class member characteristics.
[More on keywords here. ](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/)

### Example Code:

```cs
using System;
using System.Collections.Generic;
using System.Linq;
using System.Runtime.CompilerServices;
using System.Text;
using System.Threading.Tasks;

namespace AnimalClasses
{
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
        }
    };


    public class Dog : Animal
    {
        private string breed = string.Empty;
        internal Cat? cat {  get; set; }

        public Dog(string name, int age) 
        {
            this.name = name;
            this.age = age;
        }

        public Dog(string name, int age, string breed)
        {
            this.name = name;
            this.age = age;
            this.species = "canine";
        }

        //Cat can only be constructed in the dog class
        void makeCatFriend(Cat cat, string name, int age) 
        {
            cat = new Cat(name, age);
            this.cat = cat; 
        }

    };
}
```



# Supplementary Resource(s)
https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/access-modifiers
 
