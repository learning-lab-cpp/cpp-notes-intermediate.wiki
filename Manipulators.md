# Manipulators

You can format the way output is displayed on a stream. For example, you can specify the minimum width for a value when it's displayed, and whether the value should be left-aligned or right-aligned in that field width.

The way you control stream formatting is by using manipulators. Manipulators are predefined objects that you pass to the stream, to obtain the formatting effect you desire. The simplest example of a manipulator is std::endl, which tells the stream to output an end-of-line character:

```cpp
    std::cout << "Hello world" << std::endl;
```

Another simple example is std::flush, which tells the stream to flush its internal buffer to the physical device (e.g. the console) immediately. This is useful if you are displaying debugging information, because it ensures your debug message is displayed immediately (e.g. before the program might crash later on):

```cpp
    std::cout << "Here is a debug message, the value of x is " << x << std::flush;
```

Manipulators such as std::endl and std::flush don't take any parameters, and are defined in the <iostream> header file. There are other manipulators that do take parameters, and these are defined in the <iomanip> header file. A simple example is std::setw, which sets the minimum field width for the next value displayed on the stream. To use parameterized manipulators, you must include the <iomanip> header file in your code (as well as <iostream>, of course):

```cpp
    #include <iomanip>// Necessary for parameterized manipulators.
    #include <iostream>   // Necessary for general stream I/O definitions.
    …
    std::cout << std::setw(10) << -123.45 << std::endl;
```

The following demonstrations show how to achieve these formatting effects:

- Setting the field width
- Justifying a value within a field width
- Formatting floating-point values
- Additional miscellaneous formatting techniques