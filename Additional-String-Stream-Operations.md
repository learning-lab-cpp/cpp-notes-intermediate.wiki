# Additional String Stream Operations

The string-stream classes inherit from more basic classes in the C++ stream library:

- std::istringstream inherits from std::istream.
- std::ostringstream inherits from std::ostream.
- std::stringstream inherits from std::iostream, which in turn inherits from both std::istream and std::ostream.

This means you can use the capabilities defined in std::istream and std::ostream when working with string streams. For example, the following demonstration shows how to read and write binary data to a string-stream object, by using the read() and write() methods inherited from std::istream and std::ostream respectively.