Casting is used to convert one type of variable to a different type of variable. Not all variables can be converted equally between each other, for example a string cannot be converted to an int, but an int can be converted into a string. Some variables that are similar to each other (such as number variables) can easily be converted between each other without issue (such as int and long). Casting can be done both implicitly and explicitly. See below for examples of each:

## Implicit Conversion
```cs
int num = 2147483647;

long bigNum = num;
```

The long variable type can easily be given the value of an integer because it features the same abilities of an int and more.

## Explicit Conversion
(aka a cast)
```cs
class Test
{
    static void Main()

    {

        double x = 1234.7;

        int a;

        // Cast double to int.

        a = (int)x;

        System.Console.WriteLine(a);

    }

}

// Output: 1234
```

Explicit casting is necessary when data will potentially be lost after the conversion. As you can see in the above example, a double must be cast to an int because a double could have a decimal that (which int's are unable to handle). Once the casting is finished, the decimal will be removed since the int type does not support them.