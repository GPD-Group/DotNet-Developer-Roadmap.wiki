The basic idea with Files is to provide a way to move data from a computer's memory to its storage, to find that data later and move it back into memory. Data can take many forms, and can be encrypted or compressed, so it is up to the application, not the file, to deal with the structure of the data. This simple example will deal with UTF8 encoded text, but the data can be anything. We will use C#'s FileStream class which provides a way to interact with a file as a stream, or a sequence of bytes.


**A Simple Example modified from [MS Docs](https://learn.microsoft.com/en-us/dotnet/api/system.io.filestream?view=net-8.0):**

```cs
using System;
using System.IO;
using System.Text;

class Test
{
	public static void Main()
	{
		string path = @"file.txt";
		
		// We will create a file named "file.txt" if it does not already exist.
		if (!File.Exists(path)) {
			
			// The FileStream object exposes the file as a sequence of bytes that we can interact with. This is returned by the File.Create method.
			// Once we exit the using block this object is automatically disposed of.
			using (FileStream fs = File.Create(path))
			{
				// Here we create our byte sequence. In this scenario we are using UTF-8 encoded text but again this data could be any byte sequence.
				Byte[] info = new UTF8Encoding(true).GetBytes("This is some text in the file.");
				// Write all of the bytes to the file.
				fs.Write(info, 0, info.Length);
			}
		}



		// Now open the file we just created and print the contents to the console.
		using (FileStream fs = File.Open(path, FileMode.Open))
		{
			// Create an array of bytes to read the file into. The length 1024 is arbitrary.
			byte[] b = new byte[1024];
			UTF8Encoding temp = new UTF8Encoding(true);
			// Read from the FileStream until no more bytes are available and store them in the array.
			while (fs.Read(b,0,b.Length) > 0)
			{
				Console.WriteLine(temp.GetString(b));
			}
		}
	}
}
```