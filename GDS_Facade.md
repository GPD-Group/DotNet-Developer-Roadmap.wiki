Facade is a highly used design pattern that allows a high-level interface to be used to access a group of other interfaces in a subsystem. 

![image](https://github.com/GPD-Group/DotNet-Developer-Roadmap/assets/168672426/bb934254-f5af-4a79-ab05-3994821b04af)

Below is an example of the Facade design pattern in practice, with comments to explain:

```cs
using System;
namespace Facade.RealWorld
{
    /// <summary>
    /// Facade Design Pattern
    /// </summary>
    public class Program
    {
        public static void Main(string[] args)
        {
            // Facade
            Mortgage mortgage = new Mortgage(); //For this example, this is the "Facade" object that will contain other classes and interfaces
            // Evaluate mortgage eligibility for customer
            Customer customer = new Customer("Ann McKinsey");
            bool eligible = mortgage.IsEligible(customer, 125000);
            Console.WriteLine("\n" + customer.Name +
                    " has been " + (eligible ? "Approved" : "Rejected"));
            // Wait for user
            Console.ReadKey();
        }
    }
    /// <summary>
    /// The 'Subsystem ClassA' class
    /// </summary>
    public class Bank
    {
        public bool HasSufficientSavings(Customer c, int amount)
        {
            Console.WriteLine("Check bank for " + c.Name);
            return true;
        }
    }
    /// <summary>
    /// The 'Subsystem ClassB' class
    /// </summary>
    public class Credit
    {
        public bool HasGoodCredit(Customer c)
        {
            Console.WriteLine("Check credit for " + c.Name);
            return true;
        }
    }
    /// <summary>
    /// The 'Subsystem ClassC' class
    /// </summary>
    public class Loan
    {
        public bool HasNoBadLoans(Customer c)
        {
            Console.WriteLine("Check loans for " + c.Name);
            return true;
        }
    }
    /// <summary>
    /// Customer class
    /// </summary>
    public class Customer
    {
        private string name;
        // Constructor
        public Customer(string name)
        {
            this.name = name;
        }
        public string Name
        {
            get { return name; }
        }
    }
    /// <summary>
    /// The 'Facade' class
    /// </summary>
    public class Mortgage
    {
        Bank bank = new Bank(); //Here we can see that it is created a new object for the other predefined classes for yse in Mortgages. Normally one 
        Loan loan = new Loan(); // would have to create each these objects in the main thread one by one in order to use their methods, but by using a 
        Credit credit = new Credit(); //facade we can handle it all inside one class. 
        public bool IsEligible(Customer cust, int amount)
        {
            Console.WriteLine("{0} applies for {1:C} loan\n",
                cust.Name, amount);
            bool eligible = true;
            // Check creditworthyness of applicant
            if (!bank.HasSufficientSavings(cust, amount))
            {
                eligible = false;
            }
            else if (!loan.HasNoBadLoans(cust))
            {
                eligible = false;
            }
            else if (!credit.HasGoodCredit(cust))
            {
                eligible = false;
            }
            return eligible;
        }
    }
}
```