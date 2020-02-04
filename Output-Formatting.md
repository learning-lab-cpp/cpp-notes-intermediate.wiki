# Output Formatting 

If you set a minimum field width for a value, the value is right-justified by default. To take control of justification, use the std::left and std::right manipulators as follows:

```cpp
    std::cout << std::left << std::setw(10) << "hello" << "world" << std::endl;
    std::cout << std::right << std::setw(10) << "hello" << "world" << std::endl;
```

There's also a manipulator called std::internal, which justifies numeric values within the field width. The + or – sign is left-justified at the start of the field with, and the number itself is right-justified at the end of the field width:

```cpp
    std::cout << std::internal << std::setw(10) << -123.45 << std::endl;
```

Note that std::left, std::right, and std::internal apply to all subsequent outputs. 
This demonstration illustrates the use of std::left, std::right, and std::internal.