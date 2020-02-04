# Inputting and Outputting Strings

The std::string class, defined in the <string> header file, defines >> and << operators that allow you to input and output strings to/from a stream. Here's a simple example:

```cpp
    #include <iostream>
    #include <string>
    …
    std::string s;
    cin >> s;
    std::cout << "Your string is " << s << std::endl;
```

Note that the >> operator inputs a single word, i.e. it stops at the first whitespace character. If you want to input an entire line of text, you should use the std::getline() function instead. This function takes two parameters:

- The input stream, from which you want to get the input
- The std::string object, into which you want to store the value

The following example shows how to use std::getline(). The code snippet allows the user to enter his/her full name and address.

```cpp
    std::string name;
    std::cout << "Full name: ";
    std::getline(std::cin, name);
    
    std::string address;
    std::cout << "Full address: ";
    std::getline(std::cin, address);
    
    std::cout 
        << name << std::endl
        << address << std::endl;
```