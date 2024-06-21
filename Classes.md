Classes are the foundation of Object-Oriented Programming (OOP) with C# being an object-Oriented programming language it includes its own implementation of classes which has similar syntax to C++ classes/structs. 

# Introduction

Classes are a way to allow users to make "blueprints" for their own datatypes to be used to represent various things usually real-world objects and things. These user defined data structures then can be instantiated to make an object which public attributes and methods (functions) can be accessed in other contexts (more on that later). This also allows polymorphism and overall organization.

## Example:

We might want to represent a person and use that structure over and over again this would be where a class could be used. You might want a simple class that has a name, age, height, weight, marital status or any other various attribute that people might posses relevant to you.  

```cs
using System;
using System.Collections.Generic;
using System.Linq;
using System.Runtime.CompilerServices;
using System.Text;
using System.Threading.Tasks;

namespace ClassExample
{
    public class Person
    {
        public Person() { }

        public Person(string name, int age)
        {
            this.age = age;
            this.name = name;
        }
        
        public string name = string.Empty;
        protected int age;

        public void setAge(int age)
        {
            try
            {
                if (age < 0)
                {
                    age = 0;
                }
                else
                {
                    this.age = age;
                }
            }
            catch (NullReferenceException)
            {
                Console.WriteLine("Invalid null param in set age method");
            }
        }
    };


    public class Student : Person
    {
        public Student() { }

        public Student(string name, int age)
        {
            this.age = age;
            this.name = name;
        }

        public Student(string name, int age, string schoolName)
        {
            this.age = age;
            this.name = name;
            this.schoolName = schoolName;
        }

        private string? schoolName;
        
        void setSchoolName()
        {
            this.schoolName = schoolName ?? string.Empty;
        }

    }
}

```

Example of an object instance:
```cs
using ClassExample;
using AnimalClasses;

internal class Program
{
    private static void Main(string[] args)
    {
      var  student = new Student("John", 19, "STEM HS");
    }
}
```


# Class Members and Permissions  

## Members and Access Modifiers: 

Classes themselves & class members (the various variables and functions that belong to the class) have access modifiers which restrict the scopes that can use the classes and class members respectively.

Classes within a namespace can have two different types of access modifiers, public and internal. Public classes can be instantiated and used in any scope while internal classes are limited to the assembly in which they were defined. 

class members including nested classes and structs on the other hand have 6 different access modifiers; public, protected internal, protected, internal, private protected, or private.

### Inheritance:
Before we dive further into access modifiers it's important to establish what inheritance is and does. When a class inherits from another class that class receives the base classes members so long that they're not private. The class that inherits another class is called the child class, and the class being inherited is called the base class. Child classes can also be inherited creating a hierarchy. Now that we have established or reinforced what inheritance can do in C# lets further review how we can specify the scope of your class members by using access modifiers 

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


# Supplementary Resources 
https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/tutorials/classes
https://www.w3schools.com/cs/cs_classes.php
https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/inheritance