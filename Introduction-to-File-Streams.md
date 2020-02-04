# Introduction to File Streams

The standard C++ library defines three stream-based classes that allow you to read and write data to/from files using the stream operators >> and <<. These classes are defined in the <fstream> header file:

- std::ifstream inherits from std::istream, and allows you to read data from a file using the >> operator. 
- std::ofstream inherits from std::ostream, and allows you to write data to a file using the << operator.
- std::fstream inherits from both std::istream and std::ostream, and allows you to read and write data to/from a file using the >> and << operators.

All the file stream objects have an open() method that takes a filename as a parameter and opens the specified file. Likewise, there's a close() method that closes the file when you're finished with it. Consider the following example:

```cpp
    #include <fstream>
    …

    void openCloseFilesExplicitly()
    {
        // Declare file stream objects (files aren't opened yet).
        std::ofstream ofile;
        std::ifstream ifile;
        std::fstream  iofile;
    
        // Open the files.
        ofile.open("file1.dat");    // Opens file1.dat for writing.
        ifile.open("file2.dat");    // Opens file2.dat for reading.
        iofile.open("file3.dat");   // Opens file3.dat for reading/writing.
    
        // Use the files...
    
        // Close the files.
        ofile.close();
        ifile.close();
        iofile.close();
    }
```

Alternatively, you can rely on the file stream object's constructors and destructors to open/close the file. Specifically, if you pass the filename into the constructor, then the file is opened immediately. Likewise, if the file is still open when the destructor is called, then the destructor will close the file. Consider the following example:

```cpp
    #include <fstream>
    …

    void openCloseFilesImplicitly()
    {
        // Declare file stream objects (files opened implicitly by constructors).
        std::ofstream ofile("file1.dat");
        std::ifstream ifile("file2.dat");
        std::fstream  iofile("file3.dat");
    
        // Use the files...
    
    }   // Files closed implicitly by destructors.
```