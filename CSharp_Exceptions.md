Exceptions are errors that appear when running code. The cause for these exceptions can vary greatly, which is why creating solid code and using exception handling can help prevent exceptions. One of the most common ways of handling exceptions is by using a try catch statement. It will TRY a block of code, and if an exception is thrown the CATCH statement catches it and executes a different block of code in response. There are multiple different types of exceptions, and the type of exception you are trying to catch can be indicated in the catch block. Below is an example of a try catch statement. 



```cs
static double SafeDivision(double x, double y)
    {
        if (y == 0)
            throw new DivideByZeroException();
        return x / y;
    }

    public static void Main()
    {
        // Input for test purposes. Change the values to see
        // exception handling behavior.
        double a = 98, b = 0;
        double result;

        try
        {
            result = SafeDivision(a, b);
            Console.WriteLine("{0} divided by {1} = {2}", a, b, result);
        }
        catch (DivideByZeroException) // This message here indicates the type of exception that the catch statement is watching for
        {
            Console.WriteLine("Attempted divide by zero.");
        }
    }
```