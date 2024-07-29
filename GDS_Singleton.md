The Singleton Design pattern is a way of creating a SINGLE instance/object of a class that is to be used globally. This design pattern is used to prevent multiple instances/objects of a global class being created when only one should be referenced by the whole application.This can be done by creating an object, freezing it (so it cannot be changed or edited), and passing the _object_ instead of the class used to create that object.
![image](https://github.com/user-attachments/assets/15fb6e50-35f8-422d-b696-93d271c70715)

The singleton design pattern is not one that should _always_ necessarily be used, but it does have its use cases. 

Pros:

-You can be sure that a class has only a single instance.

-You gain a global access point to that instance.

-The singleton object is initialized only when it’s requested for the first time.

Cons:
-Violates the Single Responsibility Principle. The pattern solves two problems at the time.

-The Singleton pattern can mask bad design, for instance, when the components of the program know too much about each other.

-The pattern requires special treatment in a multithreaded environment so that multiple threads won’t create a singleton object several times.

-It may be difficult to unit test the client code of the Singleton because many test frameworks rely on inheritance when producing mock objects. Since the constructor of the singleton class is private and overriding static methods is impossible in most languages, you will need to think of a creative way to mock the singleton. Or just don’t write the tests. Or don’t use the Singleton pattern.


See the link below for a more detailed explanation with examples [here](https://www.geeksforgeeks.org/singleton-design-pattern/).