# Extending Streams to Support Custom Classes

The istream and ostream classes support input and output for all the basic types, but obviously they don't have any inherent support for your own custom classes. For example, if you define a point class, then you can't automatically input and output point objects to a stream. The following code would give compiler errors:

```cpp
    class point { … };
    point p1;
    std::cin >> p1;    // Compiler error, no operator >> function for point.
    std::cout << p1;   // Compiler error, no operator << function for point.
```

The good news is that you can easily define custom operator>> and operator<< functions to support stream input/output for custom classes. The techniques are idiomatic, i.e. once you've seen how to define operator>> and operator<< for one class type, then the syntax is basically the same for all other class types.

Let's see a complete example. Imagine we want to extend stream I/O to support the following simple point class (note the x and y data members are public here, for simplicity):

```cpp
    class point
    {
    public:
        int x, y;
    
        // Plus other members, as appropriate.
    };
```

Given this class, you can define a custom operator>> function as follows:

```cpp
    std::istream & operator >> (std::istream & is, point & p)
    {
        is >> p.x >> p.y;
        return is;
    }
```

Note the following points:

- The function must be named operator >>. This is an example of operator overloading in C++, whereby you can extend the meaning of standard operators to support your own custom types.
- The function must receive two parameters. The first parameter must be a std::istream reference, and represents the input stream from which the values will be obtained (e.g. std::cin). The second parameter is a point reference here, and represents the object that will be populated with input from the stream.
- Inside the function, we use the istream object just like we'd use std::cin in normal code. Specifically, we get the x and y integer values separately.
- The function must return a std::istream object by reference. This allows client code to use the >> operator in a cascaded fashion. For example, client code can ask the user to enter two point objects as follows:

```cpp
        point p1, p2;
        std::cout << "Please enter two points: ";
        std::cin >> p1 >> p2;
```

In a similar way, you can define a custom operator<< function as follows:

```cpp
    std::ostream & operator << (std::ostream & os, const point & p)
    {
        os << "[" << p.x << "," << p.y << "]";
        return os;
    }
```

Note the following points:
- The function must be named operator <<.
- The function must receive two parameters. The first parameter must be a std::ostream reference, and represents the output stream where values will be output (e.g. std::cout). The second parameter is a const point reference here, and represents the object that will be output to the stream.
- Inside the function, we use the ostream just like we'd use std::cout in normal code. Specifically, we output the point in a format [x,y].
- The function must return a std::ostream object by reference. This allows client code to use the << operator in a cascaded fashion. For example, client code can output two point objects as follows:

```cpp
    std::cout
    << "Here are your points..." << std::endl
    << p1 << std::endl
    << p2 << std::endl;
```