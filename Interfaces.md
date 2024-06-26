An interface contains basic definitions for functions that need to still be defined in another class. Interfaces are useful because they allow a class to include behavior from multiple sources in one class. This is important since C# doesn't support multiple inheritance.


```cs
interface IEquatable<T>
{
    bool Equals(T obj);
}

```
Here using the interface keyword alongside the name of the interface (Equatable) defines the interface. The method Equals is declared, but it is not fully defined. It doesn't server any functional purpose until we define what Equals does. Equals is fully defined in the Car class below: 

```cs
public class Car : IEquatable<Car> //Here we are interfacing with IEquatable
{

    public string? Make { get; set; }

    public string? Model { get; set; }

    public string? Year { get; set; }

    // Implementation of IEquatable<T> interface

    public bool Equals(Car? car) //here the Equals method is fully defined

    {

        return (this.Make, this.Model, this.Year) ==

            (car?.Make, car?.Model, car?.Year);

    }

}

```