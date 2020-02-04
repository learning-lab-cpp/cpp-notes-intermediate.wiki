# Creating a String Stream from an Existing String

The std::stringstream constructor allows you to create a string stream object from an existing std::string object. This can be useful in two scenarios:

- Overwriting an existing string with new content.
- Parsing an existing formatted string to extract values.

The following code snippet illustrates the first scenario, where we create a std::stringstream object to overwrite an existing string with new content. The existing string contains 20 asterisk characters initially, and we overwrite some of this content with a person's name (Jane), age (42), and salary (15000):

```cpp
    // Create a stringstream object to write to an existing string.
    std::string str = "********************";
    std::stringstream stream(str);
    
    // Do some output.
    stream << "Jane" << " " << 42 << " " << 15000;
        
    // See the effect.
    std::cout << stream.str() << std::endl;
```

This code snippet displays the following output on the console (note that the formatted output "Jane 42 15000" has overwritten the first 13 asterisks in the string, leaving 7 remaining asterisks at the end of the string):

    Jane 42 15000*******  

The following code snippet illustrates the second scenario, where we create a std::stringstream object to parse an existing formatted string to extract values. The existing string contains the formatted data "Jane 42 15000", and we extracts the name, age, and salary:

```cpp
    // Create a stringstream object to read from an existing string.
    std::string str = "Jane 42 15000";
    std::stringstream stream(str);
    
    // Read formatted data from stringstream.
    std::string name;
    int age;
    double salary;
    stream >> name >> age >> salary;
    
    std::cout
        << "Name: " << name << std::endl
        << "Age: " << age << std::endl
        << "Salary:" << salary << std::endl;
```

This code snippet displays the following output on the console:

    Name: Jane
    Age: 42
    Salary:15000