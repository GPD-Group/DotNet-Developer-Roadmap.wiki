**What are they?**
  1. **Delegate**  - _“is a type that represents reference to methods with a particular parameter list and return type. When you instantiate a delegate, you can associate its instance with any method with a compatible signature and return type. You can invoke (or call) the method through the delegate instance. Delegates are used to pass methods as arguments to other methods. Event handlers are nothing more than methods that are invoked through delegates. You create a custom method, and a class such as a windows control can call your method when a certain event occurs”_ - https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/delegates/
* Delegates are similar to C++ function pointers, but delegates are fully object-oriented, and unlike C++ pointers to member functions, delegates encapsulate both an object instance and a method.
* Delegates allow methods to be passed as parameters.
* Delegates can be used to define callback methods.
* Delegates can be chained together; for example, multiple methods can be called on a single event.
* Methods don't have to match the delegate type exactly. For more information, see [Using Variance in Delegates](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/covariance-contravariance/using-variance-in-delegates).
* Lambda expressions are a more concise way of writing inline code blocks. Lambda expressions (in certain contexts) are compiled to delegate types. For more information about lambda expressions, see [Lambda expressions](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions)
  
2. **Event** – _“enable a [class](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/class) or object to notify other classes or objects when something of interest occurs. The class that sends (or raises) the event is called the publisher and the classes that receive (or handle) the event are called subscribers.”_ - https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/events/

3. **Example Code of a Custom Event and Delegate**:

```cs
using System;
					
public class Program
{
	public static void Main()
	{
            //Example usage of Event and Subscriber using custom event with .Net EventHandler<T>
	    TestEvent e = new TestEvent();
	    SomeSubscriber s = new SomeSubscriber(e);
	    e.SetText("HI");
	    e.SetText("Bye");
            //Example usage of Event and Subscriber using custom delegate
            TestEventWithCustomDelegate te = new TestEventWithCustomDelegate();
	    SomeSubscriberV2 s = new SomeSubscriberV2(te);
            te.SetText("HI");
	    te.SetText("Bye");
	}
}


//A Custom Event - (Publisher)
public class TestEvent
{
	//Declare a property of type event, and set it's EventHandler delegate type 
	//EventHandler is a built in C# delegate
        public event EventHandler<TextChangedEventArgs> TextChanged;
	//A text property of the class
	private string _text;
	//A getter method
	public string GetText() => _text;
	//A setter method
	//Rasies the TextChanged Event
	public void SetText(string t)
	{	
		//Call the TextChanged event, passing in the Event object and it's arguments
		TextChanged(this, new TextChangedEventArgs { OldText = _text, NewText = t });
		_text = t;
	}
	
	//The Publish Event Method
	protected virtual void OnTextChanged(TextChangedEventArgs e)
        {
		 //create an Event Handler and set it to the TextChanged delegate (EventHandler)
                 EventHandler<TextChangedEventArgs> handler = TextChanged;
                 if (handler != null)
                 {
                    handler(this, e);
                 }
        }
	
}

//Custom Event Arguments
public class TextChangedEventArgs : EventArgs
{
    public string NewText {get; set;}
    public string OldText {get; set;}
}

//A subscriber to the TestEvent (publisher)
public class SomeSubscriber
{
	//The subscriber takes a private property of the publisher Event class
	private readonly TestEvent te;
	//Inject the TestEvent object into the subscriber via construction
        public SomeSubscriber(TestEvent te)
	{
	    te.TextChanged += WriteToConsole;
	}
	
	//When the TextChanged event occurs, print the arguments to the console
	public void WriteToConsole(object sender, TextChangedEventArgs e)
	{
	    Console.WriteLine("Event Trigger");
	    Console.WriteLine($"Old Text: {e.OldText}");
	    Console.WriteLine($"New Text: {e.NewText}");
	}
}

//Same example using custom delegate:

//A Custom Event - (Publisher)
public class TestEventWithCustomDelegate
{
	
	public delegate void TextChanged(object sender, TextChangedEventArgs e);
	
	//A text property of the class
	private string _text;
	//A getter method
	public string GetText() => _text;
	//A setter method
	//Rasies the TextChanged Event
	public void SetText(string t)
	{	
	    //Call the TextChanged event, passing in the Event object and it's arguments
	    TextHasChanged(this, new TextChangedEventArgs { OldText = _text, NewText = t });
	    _text = t;
	}
	
	public event TextChanged TextHasChanged;
}

//Subscriber Version 2 using Event with custom delegate
public class SomeSubscriberV2
{
	private readonly TestEventWithCustomDelegate te;
	//Inject the TestEvent object into the subscriber via construction
        public SomeSubscriberV2(TestEventWithCustomDelegate te)
	{
		te.TextHasChanged += WriteToConsole;
	}
	public void WriteToConsole(object sender, TextChangedEventArgs e)
	{
		Console.WriteLine("Event Trigger");
		Console.WriteLine($"Old Text: {e.OldText}");
		Console.WriteLine($"New Text: {e.NewText}");
	}
}
```

