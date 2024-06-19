Operators are used to perform operations on variables. There are different types of operators, such as arithmetic operators, comparison operators, boolean operators, equality operators, and more. This article will the basics for each of these different types of operators.


# Arithmetic Operators

These types of operators are mainly used for numeric variable types like int, long, double, etc. Different integral types can also be performed on using arithmetic operators, however they are converted to integers to do so (examples include byte, char, short, etc.). While arithmetic operators are mainly used with integral type variables, there are instances where they can be used on other types of variables. One example is combining two strings together with the + operator. We will now go into detail on some of the different types of Arithmetic operators.

## The + (Addition) operator

The addition operator is used to add variables together. See below examples:

### Example 1

**int number = 1+2;**

**Console.WriteLine(number);**

**-----------Result-----------**

**3**

**------------------------------**

### Example 2

**int number = 3;**

**int other_number = 4;**

**Console.WriteLine(number + other_number);**

**-----------Result-----------**

**7**

**------------------------------**

## The - (Subtraction) operator

The subtraction operator subtracts the value of variables.

### Example 1

**int number = 3-1;**

**Console.WriteLine(number);**

**-----------Result-----------**

**2**

**-----------------------------**

### Example 2

**int number = 3;**

**int other_number = 3;**

**last_number = other_number - number**

**Console.WriteLine(last_number);**

**Console.WriteLine(other_number-number);**

-----------Result-----------

**0**

**0**

**----------------------------**

## The * (Multiplication) operator

**The subtraction operator multiplies the value of variables.**

### Example

**int number = 4;**

**int other_number = 4;**

**Console.WriteLine(number*other_number);**

**-----------Result-----------**

**16**

**-----------------------------**

## The / (Division) operator

**The subtraction operator multiplies the value of variables.**

### Example 1

**int number = 4;**

**int other_number = 4;**

**Console.WriteLine(number/other_number);**

**-----------Result-----------**

**1**

**-----------------------------**

When dividing integer variables, the results will be rounded towards zero unless a float, decimal, or double type is used to divide it.

### Example 2

**int number = 9;**

**int other_number = 2;**

**double other_number_double = 2.0;

**Console.WriteLine(number/other_number);**

**Console.WriteLine(number/other_number_double);**

**-----------Result-----------**

**4**    (because it was divided by an int it rounded 4.5 towards zero, so 4)

**4.5**     (since a double was used to divide instead of an int, the value stays at 4)

**-----------------------------**

When dividing double/decimal/float variables, the results will be equal to the quotient of the two variables.

### Example 2

**Console.WriteLine(2.3f/8.6f);**          (The f after the number indicates that it is a float value).

**-----------Result-----------**

**0.2674418**

**-----------------------------**

## The ++ (Increment) operator

The increment operator will increase the value of an integral variable by exactly 1. There are two ways the increment operator can be used on an integer, with those being as a prefix or as a postfix.

Using the increment operator as a postfix will increase the variable's value _after_ it has been used or read.

### Example 1
int i = 3;
**Console.WriteLine(i);   // output: 3**
**Console.WriteLine(i++); // output: 3**    (The value is read first, then added to afterwards)
**Console.WriteLine(i);   // output: 4**

Using the increment operator as a prefix will increase the variable's value _before_ it is used or read.

### Example 2
int i = 3;
**Console.WriteLine(i);   // output: 3**
**Console.WriteLine(++i); // output: 4**    (The value is added to first, then read afterwards)
**Console.WriteLine(i);   // output: 4**


## The -- (Decrement) operator

The decrement operator will decrease the value of an integral variable by exactly 1. There are two ways the decrement operator can be used on an integer, with those being as a prefix or as a postfix.

Using the increment operator as a postfix will increase the variable's value _after_ it has been used or read.

### Example 1

**int i = 3;**

**Console.WriteLine(i);   // output: 3**

**Console.WriteLine(i--); // output: 3**    (The value is read first, then subtracted from afterwards)

**Console.WriteLine(i);   // output: 2**

Using the increment operator as a prefix will increase the variable's value _before_ it is used or read.

### Example 2

**int i = 3;**

**Console.WriteLine(i);   // output: 3**

**Console.WriteLine(--i); // output: 2**    (The value is subtracted from first, then read afterwards)

**Console.WriteLine(i);   // output: 2**

To learn more about C# Arithmetic Operators, visit the Microsoft Learn page here:

[https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/arithmetic-operators](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/arithmetic-operators)



# Boolean Logical Operators

Boolean logical operators are used to perform logical operations with bool (true or false) operands. These are commonly used in conditional statements that are checking whether one or more conditions are true in order for a specified event to take place.

##Logical Negation Operator !

The negation operator will give the negation of the boolean operand it is attached to.

###Example

bool passed = false;

Console.WriteLine(!passed);  // output: True

Console.WriteLine(!true);    // output: False

Another way of thinking of the negation operand is as if one were attaching the word NOT to an operand. For example, !true is the same as NOTtrue. If something is not true, then it must be false, therefore !true = false.

##Logical AND operator &

The AND operator is used to compute/compute the boolean status of its operands.

Example 1


