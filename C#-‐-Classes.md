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

# Supplementary Resources 
https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/tutorials/classes
https://www.w3schools.com/cs/cs_classes.php
https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/inheritance