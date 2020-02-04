# File Open Modes
When you open a file, either by specifying a filename in the file stream constructor or by calling the open() method explicitly, you can optionally specify a mode parameter. The mode is a combination of the following bit flags:

- std::ios_base::in
- Specifies the file will be opened for input operations. This is the default mode for std::ifstream objects.
- std::ios_base::out
- Specifies the file will be opened for output operations. This is the default mode for std::ofstream objects.
- std::ios_base::binary
Specifies the file will be opened in binary mode, i.e. no formatting will be applied to values when they are read or written. For example, the double value 3.14 will be written as an 8-byte double value. The default is text mode, whereby values will be formatted as text when they are read or written. For example, the double value 3.14 will be written as the four characters '3', '.', '1', and '4'.
- std::ios_base::ate
- Specifies the initial position for read/write operations is at the end of the file. The default initial position for read/write operations is at the start of the file.
- std::ios_base::app
- Specifies that all output operations will occur at the end of the file, thereby preserving the existing content in the file.
- std::ios_base::trunc
If you open an existing file for output operations, this flag causes the existing content to be deleted and replaced with the new content that you write in your application.

You can combine these flags together by using the bitwise OR operator (|). For example, the following code snippet shows two ways to open an output file in binary mode, to append new content at the end of the file:

```cpp
    std::ofstream ofile1;
    ofile1.open("file1.dat", std::ios_base::binary | std::ios_base::app);

    std::ofstream ofile2("file2.dat", std::ios_base::binary | std::ios_base::app);
```

Note that you don't need to specify the std::ios_base::out bit flag for std::ofstream objects (or the std::ios_base::in bit flag for std::ifstream objects), because these modes are assumed for these types of file stream objects. 

The default mode for std::fstream objects is std::ios_base::in | std::ios_base::out. However, if you specify a mode explicitly, then the mode you specify will overwrite the default; if you want the std::ios_base::in and std::ios_base::out bit flags to apply, then you must reinstate them explicitly. Consider the following example:

```cpp
    // Default file mode applies here, i.e. std::ios_base::in | std::ios_base::out.  
    std::fstream iofile1("iofile1.dat");   
    
    // File mode is just std::ios_base::binary.  
    std::fstream iofile2("iofile2.dat", std::ios_base::binary);
    
    // File mode is just std::ios_base::binary | std::ios_base::in | std::ios_base::out.  
    std::fstream iofile3("iofile3.dat", std::ios_base::binary | std::ios_base::in | std::ios_base::out);
```

After you've opened a file, you can call the is_open() method to determine if the file has been opened successfully. Here's a simple example:

```cpp
    if (somefile.is_open())
    {
        // File opened OK, so use it…
        
        // Close the file when we're done.
        somefile.close();
    }
    else
    {
        std::cerr << "Couldn't open file" << std::endl;
    }  
```