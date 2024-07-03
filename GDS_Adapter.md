The Adapter design pattern is useful for adapting the interface of an existing class to be used as another interface. 
![image](https://github.com/GPD-Group/DotNet-Developer-Roadmap/assets/168672426/2d92fbbb-61a5-48ca-bdaa-d29880f2a758)





In the below example, the adapting design pattern will be used to adapt a legacy printer method to use a new method in an existing system. There are multiple parts to the adapter design pattern, so this will break down what each part is as apart of the example. 


1. Target Interface (Printer)
The interface that the client code expects.


```cs
// Target Interface
 
class Printer {
public:
    virtual void print() = 0;
};
```

2. Adaptee (LegacyPrinter)
The existing class with an incompatible interface.

```cs
// Adaptee
 
class LegacyPrinter {
public:
    void printDocument() {
        std::cout << "Legacy Printer is printing a document." << std::endl;
    }
};
```

3. Adapter (PrinterAdapter)
The class that adapts the LegacyPrinter to the Printer interface.

```cs
// Adapter
 
class PrinterAdapter : public Printer {
private:
    LegacyPrinter legacyPrinter;
 
public:
    void print() override {
        legacyPrinter.printDocument();
    }
};
```

4. Client Code
The code that interacts with the Printer interface.

```cs
// Client Code
 
void clientCode(Printer& printer) {
    printer.print();
}
```

Complete Code for the above example:

```cs
// Adapter Design Pattern Example Code
 
#include <iostream>
 
// Target Interface
class Printer {
public:
    virtual void print() = 0;
};
 
// Adaptee
class LegacyPrinter {
public:
    void printDocument() {
        std::cout << "Legacy Printer is printing a document." << std::endl;
    }
};
 
// Adapter
class PrinterAdapter : public Printer {
private:
    LegacyPrinter legacyPrinter; //creates the legacy printer object that needs adapted
 
public:
    void print() override { //The adapting happens here where the print method is overiden by the the printer adapter to use the older printDocument method from the legacy interface
        legacyPrinter.printDocument(); 
    }
};
 
// Client Code
void clientCode(Printer& printer) {
    printer.print(); //calls print method from adapter
}
 
int main() {
    // Using the Adapter
    PrinterAdapter adapter; //Creates an adapter object
    clientCode(adapter);
 
    return 0;
}
```

