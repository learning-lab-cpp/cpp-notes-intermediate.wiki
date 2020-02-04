# Reading and Writing Text Data

The std::ifstream class inherits from std::istream, which means you can use the >> operator to read data from a file. Likewise, the std::ofstream class inherits from std::ostream, which means you can use the << operator to write data to a file. 

In addition to the >> and << operators, you can also use the other members defined in the std::istream and std::ostream classes. In the same way, you can use methods such as std::getline() to read an entire line of text from a file stream object.

The following code example shows how to write several lines of text to a file. We create an std::ofstream object, which implicitly opens the file in output mode. We then use the << operator, inherited from std::ostream, to write text to the file. At the end of the code snippet, we close the file so that it can be accessed by other applications (or reopened in a different mode later in our application):

```cpp
    std::ofstream ofile("file1.txt");
    if (ofile.is_open())
    {
        ofile << "Here is line 1." << std::endl;
        ofile << "Here is line 2." << std::endl;
        ofile << "Here is line 3." << std::endl;
        ofile.close();
    
        std::cout << "Finished writing text to file1.txt." << std::endl;
    }
    else
    {
        std::cerr << "Couldn't open file1.txt for writing." << std::endl;
    }
```
 
If you run the code above, it will write the following contents to file1.txt:

Here is line 1.
Here is line 2.
Here is line 3.

The following code example shows how to read the contents of file1.txt. We create an std::ifstream object, which implicitly opens the file in input mode. We then set up a loop and call std::getline() on each loop iteration, to read an entire line of text at a time. std::getline() returns false at the end of file, which terminates the loop:

```cpp
    std::ifstream ifile("file1.txt");
    if (ifile.is_open())
    {
        std::string line;
        while (std::getline(ifile, line))
        {
            std::cout << line << std::endl;
        }

        ifile.close();        
    
        std::cout << "Finished reading text from file1.txt." << std::endl;
    }
    else
    {
        std::cerr << "Couldn't open file1.txt for reading." << std::endl;
    }
```