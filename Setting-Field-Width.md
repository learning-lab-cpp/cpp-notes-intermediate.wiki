# Setting Field Width

The std::setw() manipulator sets the minimum field width for the next value displayed. Here's a simple example, which displays a text value in a minimum field width of 10 characters:

```cpp
    const char * message = "wibble";
    std::cout << "[" << std::setw(10) << message << "]" << std::endl;
```

Note that std::setw() only applies to the next value. The default minimum field width is 0 characters. std::setw() does not cause truncation – if the value exceeds the minimum field width, it will be displayed in full.