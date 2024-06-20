Classes are the foundation of Object-Oriented Programming (OOP) with C# being an object-Oriented programming language it includes its own implementation of classes which has similar syntax to C++ classes/structs. 

# Introduction

Classes are a way to allow users to make "blueprints" for their own datatypes to be used to represent various things usually real-world objects and things. These user defined data structures then can be instantiated to make an object which public attributes and methods (functions) can be accessed in other contexts (more on that later). This also allows polymorphism and overall organization.

# Class Members and Permissions  

## Members and Access Modifiers 

Classes themselves & class members (the various variables and functions that belong to the class) have access modifiers which restrict the scopes that can use the classes and class members respectively.

Classes within a namespace can have two different types of access modifiers, public and internal. Public classes can be instantiated and used in any scope while internal classes are limited to the assembly in which they were defined. 

class members including nested classes and structs on the other hand have 6 different access modifiers; public, protected internal, protected, internal, private protected, or private.

### Inheritance
Before we dive further into access modifiers it's important to establish what inheritance is and does. When a class inherits from another class that class receives the base classes members so long that they're not private. The class that inherits another class is called the child class, and the class being inherited is called the base class child classes can also be inherited creating a hierarchy.  Now that we have established or reinforced what inheritance can do in C# lets further review how we can specify the scope of your class members by using access modifiers 

Notes: 
Inherited members can be hidden or overwritten using the new keyword with a child class member which has the same name.
C# classes can only Inherit one class 

Keywords like const, static, and read only can also be appended to class member declarations to further restrict and add to class member characteristics.


# Supplementary Resources 
https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/tutorials/classes
https://www.w3schools.com/cs/cs_classes.php
https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/inheritance