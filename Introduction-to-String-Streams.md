# Introduction to String Streams

The standard C++ library defines a std::stringstream class that allow you to read and write data to/from a string using the stream operators >> and <<. The std::stringstream class is defined in the <sstream> header file. std::stringstream inherits from std::iostream, so it inherits all the capabilities from this class.

The following example shows how to write formatted data to a std::stringstream object, by using the << operator. The code snippet writes a person's name, age, and salary to a std::stringstream object. Notice we insert a space character between the fields, just like you might do if you were displaying the information on the console:

```cpp
    #include <sstream>// For std::stringstream.
    …
    
    std::stringstream stream;
    stream << "Jane" << " " << 42 << " " << 15000 << std::endl; 
```

The following example shows how to read formatted data from a std::stringstream object, by using the >> operator. The code snippet reads the person's name, age, and salary from the std::stringstream object we created earlier:

```cpp
        #include <sstream>// For std::stringstream.
        #include <string> // For std::string.
        #include <iostream>   // For std::cout etc. 
        …
            
        std::string name;
        int age;
        double salary;
        stream >> name >> age >> salary;
            
        std::cout
        << "Name: " << name << std::endl
        << "Age: " << age << std::endl
        << "Salary:" << salary << std::endl;
```