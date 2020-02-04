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

C++ streams have three ways to format floating-point values:

- Fixed format – always displays a number, a decimal point, and a fraction part (i.e. it never uses scientific format such as 1.23e5, regardless of how big or small the number is)
- Scientific format – always uses scientific format such as 1.23e5
- General format – uses fixed format if the number isn't too big or small, otherwise uses scientific format. This is the default format.

To take control of floating-point formatting, use the std::fixed and std::scientific manipulators. std::fixed and std::scientific apply to all subsequent outputs.  For example:

```cpp
    double pi = 3.14159265358979;
    std::cout << std::fixed << pi << std::endl;
    std::cout << std::scientific << pi << std::endl;
```

There is no manipulator called std::general. Rather, if you want to re-establish the general formatting, you must call the unsetf() function upon the stream object, to unset the internal bit-fields that represent fixed and scientific formatting:

```cpp
    std::cout.unsetf(std::ios::fixed | std::ios::scientific);
```

There are several manipulators that allow you to fine-tune exactly how you want your values to be formatted. We explore these manipulators in this topic. All manipulators discussed here apply for all subsequent values passed to the stream.

The std::showpos and std::noshowpos manipulators allow you to specify whether you want the + sign to be displayed alongside positive numbers. The default is for the + sign not to be displayed. Here's a simple example:

```cpp
    int x, y, z;
    std::cout << std::showpos;
    std::cout << x << " " << y << " " << z << std::endl;
    std::cout << std::noshowpos;
    std::cout << x << " " << y << " " << z << std::endl;
```

The std::dec, std::oct, and std::hex manipulators allow you to specify whether numbers should be formatted in decimal, octal, or hexadecimal. The default is decimal. The std::showbase manipulator is also quite handy, because it causes the number base to be displayed alongside numbers (i.e. a leading 0 for octal numbers, and a leading 0x for hexadecimal numbers). The std::noshowbase manipulator stops the number base from being displayed. Here's a simple example:

```cpp
    std::cout << std::showbase;
    std::cout << 64 << std::endl;
    std::cout << std::oct << 64 << std::endl;
    std::cout << std::hex << 64 << std::endl;
    std::cout << std::noshowbase;
```

The std::uppercase manipulator causes numbers to be formatted with uppercase letters where necessary (i.e. A-F in hex numbers, X in the 0X prefix, and E for scientific formatting). The std::nouppercase manipulator stops letters being displayed in uppercase. Here's a simple example:

```cpp
    std::cout << std::hex;
    std::cout << 123456789 << std::endl;
    std::cout << std::uppercase   << 123456789 << std::endl;
    std::cout << std::nouppercase << 123456789 << std::endl; 
```