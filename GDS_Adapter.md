The Adapter design pattern is useful for adapting the interface of an existing class to be used as another interface. 
![image](https://github.com/GPD-Group/DotNet-Developer-Roadmap/assets/168672426/2d92fbbb-61a5-48ca-bdaa-d29880f2a758)





In the below example, the adapting design pattern will be used to adapt a legacy printer method to use a new method in an existing system. There are multiple parts to the adapter design pattern, so this will break down what each part is as apart of the example. 


1. Target Interface (Printer)
The interface that the client code expects.

C++

```cs
// Target Interface
 
class Printer {
public:
    virtual void print() = 0;
};
```

2. Adaptee (LegacyPrinter)
The existing class with an incompatible interface.

C++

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

C++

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

C++

```cs
// Client Code
 
void clientCode(Printer& printer) {
    printer.print();
}
```

Complete Code for the above example:
C++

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
    LegacyPrinter legacyPrinter;
 
public:
    void print() override {
        legacyPrinter.printDocument();
    }
};
 
// Client Code
void clientCode(Printer& printer) {
    printer.print();
}
 
int main() {
    // Using the Adapter
    PrinterAdapter adapter;
    clientCode(adapter);
 
    return 0;
}
```

