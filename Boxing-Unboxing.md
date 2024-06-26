	A. What is it? 
	   1. Boxing – Refers to converting a Value type to a Reference type.
           2. Unboxing – Refers to converting a Reference type to a Value type.
	B. Background Information:
           1.There are 3 data Types in C#, Value, Reference and Pointer types.
           2.Value types live on the stack, Reference types live on the heap.
        C. Example code:
        
        ```csharp
        //Boxing
        int num = 23;
        //We box the Value type num to an object of data type Reference
        //The value of num is copied and stored as a reference type
        object number = num;
        Console.WriteLine(num); //Prints 23
        Console.WriteLine(number); //Prints 23
        //Changing the value of the Value Type num, doesn’t affect the value of
        //the reference type number as it’s a copy of the value type on the heap
        //and the value type is on the stack
        num = 1000;
        Console.WriteLine(num); //Prints 1000
        Console.WriteLine(number); //Prints 23

        //Unboxing
        object number = 500; //Set a Reference type to 500
        int num = (int)number; //Unbox this from object to Value type int
        Console.WriteLine(num); //Prints 500
        Console.WriteLine(number); //Prints 500
        //We change the value of the Value type to 1000, and again this does not
        //change the value of the Reference type
        num = 1000;
        Console.WriteLine(num); //Prints 1000
        Console.WriteLine(number); //Prints 500
        ```
        
        D. Notes: 
           1. When trying to unbox from a reference type to a value type, if the reference type cannot be converted, it will throw an exception.
           2. Reference(s): https://www.geeksforgeeks.org/c-sharp-boxing-unboxing/

        E. When to use it?
           1. ArrayList - expects its elements to be of type object, so if you wanted an ArrayList of type int, it would be boxing these values to Reference Type object behind the scenes.
           2. This exists for old versions of .Net where there needed to be a way to convert from Value Type to Reference Type, and vice versa.
