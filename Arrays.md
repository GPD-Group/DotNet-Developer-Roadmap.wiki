**What is it?**
  1. An array is a collection of elements of a fixed length.
  2. It either must contain elements of the same type, or if you want to store a mix of different element types, you can use object.
  3. There are 3 types of Arrays, Single-Dimensional, MultiDimensional, and Jagged.
  4. Array implements both IEnumerable and IList.
  5. Arrays are zero based, meaning the first element is at index zero.

**Example Code:**

    //Single-Dimensional Array
    int[] myInts = new int[2];
    //Multi-Dimensional Array – of size 2 dimensions and arrays of length 3
    int[,] myMultiInts = new [2,3] { { 1,2,3}, {4,5,6} }
    //when iterating a multidimensional array it is suggested to use a traditional for loop
    
    //We can use the GetLength() method passing in the dimension of the array you wish to get
    for(int i = 0; i < myMultiInts.GetLength(0); i++)
    {
	   //Prints 1,2,3,4,5,6
	   for(int j = 0; j < myMultiInts.GetLength(1); j++)
       {
	       Console.WriteLine(myMultiArray[i, j]);	
	   }
    }
    //Jagged Arrays
    //declare a jagged array of 3 arrays
    int[][] myJaggedArray = new int[3][];
    //array 1 has 2 elements
    myJaggedArray[0] =  new int[] {0,1};
    //array 2 has 3 elements
    myJaggedArray[1] = new int[] {2,3,4};
    //array 3 has 4 elements
    myJaggedArray[2] = new int[] {5,6,7,8};
		
    //Again it is recommended to use traditional for loop to iterate
    for(int i = 0; i < myJaggedArray.Length; i++)
    {
	    for(int j = 0; j < myJaggedArray[i].Length; j++)
	    {
	        Console.WriteLine(myJaggedArray[i][j]);	
	    }
    } 

**Notes**
  1. Reference: https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/arrays
  2. C# 12 (.Net 8) has array initializers for Jagged arrays, like:
 
    int[][] = new int[2] { [0,1], [2,3,4] };

