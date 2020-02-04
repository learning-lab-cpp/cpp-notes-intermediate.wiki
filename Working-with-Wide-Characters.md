# Working with Wide Characters

C++ has a standard type named wchar_t, which represents wide characters. Wide characters are useful if you need to represent non-roman character sets. C++ also defines a set of related classes and objects that allow you to work with wide characters in your code:

- std::wstring represents a string of wide characters.
- std::wistream, std::wostream, and std::wstream allow you to input and output wide characters. std::wcin and std::wcout are predefined instances of std::wistream and std::wostream respectively.
- std::wistringstream, std::wostringstream, and std::wstringstream allow you to input and output wide characters to/from a string.

The following code snippet shows how to read and write wide-character strings from a string stream:

```cpp
    std::wstringstream stream;
    
    stream << "Jane" << " " << 42 << " " << 15000 << std::endl;
    
    std::wstring formattedString = stream.str();
    std::wcout << formattedString;
    
    std::wstring name;
    int age;
    double salary;
    stream >> name >> age >> salary;
    
    std::wcout
        << "Name: " << name << std::endl
        << "Age: " << age << std::endl
        << "Salary:" << salary << std::endl;
```