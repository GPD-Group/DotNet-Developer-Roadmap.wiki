Casting is used to convert one type of variable to a different type of variable. Not all variables can be converted equally between each other, for example a string cannot be converted to an int, but an int can be converted into a string. Some variables that are similar to each other (such as number variables) can easily be converted between each other without issue (such as int and long). Casting can be done both implicitly and explicitly. See below for examples of each:

## Implicit Conversion

```int num = 2147483647;```

```long bigNum = num;```


## Explicit Conversion
(aka a cast)

`class Test`
`{`
    `static void Main()`
    `{`
        `double x = 1234.7;`
        `int a;`
        `// Cast double to int.`
        `a = (int)x;`
        `System.Console.WriteLine(a);`
    `}`
`}`
`// Output: 1234`