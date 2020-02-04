# A Closer Look at istream and ostream

istream and ostream aren't actually classes in their own right. Rather, they are typedefs (i.e. aliases) that represent character-based instantiations of the basic_istream and basic_ostream template classes respectively:

- typedef basic_istream<char> istream;
- typedef basic_ostream<char> ostream;

The basic_istream class defines a suite of operator >> functions that allow you to input values into built-in types. The following example shows how to input values for several built-in types:

```cpp
    short s;
    std::cin >> s;
    
    int i;
    std::cin >> i;
    
    long l;
    std::cin >> l;
    
    unsigned short us;
    std::cin >> us;
    
    unsigned int ui;
    std::cin >> ui;
    
    unsigned long ul;
    std::cin >> ul;
    
    float f;
    std::cin >> f;
    
    double d;
    std::cin >> d;
    
    long double ld;
    std::cin >> ld;
    
    bool b;
    std::cin >> b;  // You must enter 0 or 1
    
    void * ptr;
    std::cin >> ptr;  // You can enter an address, e.g. FFFF
```

Similarly the basic_ostream class defines a suite of operator << functions that allow you to output built-in type values. For example, we can output all the variables from the previous code listing as follows:

```cpp
    std::cout
        << s   << std::endl
        << i   << std::endl
        << l   << std::endl
        << ui  << std::endl
        << ul  << std::endl
        << f   << std::endl
        << d   << std::endl
        << ld  << std::endl
        << b   << std::endl
        << ptr << std::endl;
```