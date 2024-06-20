Parameters act as a way of passing information for methods to use. Some different types of parameters include named, ref, out, optional, dynamic, value, and more.

Value parameters are the most commonly used type of parameter, and are used to pass a value of a specified type in a specified order. For example:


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

