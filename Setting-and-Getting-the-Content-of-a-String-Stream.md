# Setting and Getting the Content of a String Stream

You can set or get the content of a std::stringstream object, by calling the str() method. There are two overloaded versions of this method:

```cpp
    // Set the content for a string stream.
    void str(const string & s);
    // Get the content for s string stream.
    std::string str() const;
```

The following code snippet shows how to set and get the content of a string stream:

```cpp
        // Create a stringstream object.
        std::stringstream stream;
        
        // Set the string content for a stringstream.
        stream.str("Jane 42 15000");
        
        // Get the content from a stringstream.
        std::cout << "Content of string stream: " << stream.str() << std::endl;
        
        // We can still use the stringstream as stream of formatted data.
        std::string name;
        int age;
        double salary;
        stream >> name >> age >> salary;
        
        std::cout
            << "Name: " << name << std::endl
            << "Age: " << age << std::endl
            << "Salary:" << salary << std::endl; 
```