Parameters act as a way of passing information for methods to use. Some different types of parameters include named, ref, out, optional, dynamic, value, and more. Below are a couple parameter type explanations: 

**Value parameters** are the most commonly used type of parameter, and are used to pass a value of a specified type in a specified order. For example:


    static public void Main() 
    { 
  
        string str1 = "big"; 

        string str2 = "feet"; 

        string res = addstr(str1, str2); 

        Console.WriteLine(res); //result will be bigfeet

    } 
  
    public static string addstr(string s1, string s2) 

    { 

        return s1 + s2; 

    } 

**Reference parameters** are used to pass a reference of a variables memory location and not just the value of the variable. Modifying this reference variable in a method will modify the variable in all locations it is being used. For example:

    public static void Main() 
    { 
  
        string val = "Dog"; 
  
        // Pass as a reference parameter 
        CompareValue(ref val); 
  
        Console.WriteLine(val);  //This prints cat because the variables memory was modified by the CompareValue method since it was passed as a ref 
                                  parameter
    } 
  
    static void CompareValue(ref string val1) 

    { 

        if (val1 == "Dog")  

        { 

            Console.WriteLine("Matched!"); 

        } 
  
        // Assigning new value 

        val1 = "Cat"; 

    } 

**Named parameters** are used to specify the exact name that each variable will be associated with when it is passed into a method. Named parameters can be sent into a method in any order because they are already assigned to a variable that will be used in the method (hence the order doesn't matter). This is in contrast to value parameters that don't require being assigned to a specific variable in the method, but they must be sent in the specific order that the method requires. An example of named parameters:

    // addstr contain three parameters 
    public static void addstr(string s1, string s2, string s3) 
    { 
        string result = s1 + s2 + s3; 
        Console.WriteLine("Final string is: " + result); 
    } 
  
    // Main Method 
    static public void Main() 
    { 
        // calling the static method with named  
        // parameters without any order 
        addstr(s1: "Geeks", s2: "for", s3: "Geeks"); 
                     
    } 

To read more about parameters, use the link below to access more resources on this topic:

[https://www.geeksforgeeks.org/c-sharp-method-parameters/](https://www.geeksforgeeks.org/c-sharp-method-parameters/)