_Sample_  

Person.h

```h
class Person
{
    private:
        std::string firstName;
        std::string lastName;
        int age;
    
    public:
        // Constructors and destructor
        Person();
        Person(std::string, std::string);
        Person(std::string, std::string, int);
        ~Person();
        
        // Setters
        void setFirstName(std::string);
        void setLastName(std::string);
        void setAge(int);

        // Getters
        std::string getFirstName();
        std::string getLastName();
        int getAge(); 
};
```

Person.cpp

```cpp
#include <iostream>
#include "Person.h"

Person::Person()
    : firstName{}, lastName{}, age{}
{}

Person::Person(std::string initial_firstName, std::string initial_lastName)
    : firstName{initial_firstName}, lastName(initial_lastName), age{}
{}

Person::Person(std::string initial_firstName, std::string initial_lastName, int initial_age)
    : firstName{initial_firstName}, lastName(initial_lastName), age{initial_age}
{}

Person::~Person()
{
    std::cout << "Person destructor called" << '\n';
}

void Person::setFirstName(std::string initial_firstName)
{
    this -> firstName = initial_firstName;
}

void Person::setLastName(std::string initial_lastName)
{
    this -> lastName = initial_lastName;
}

void Person::setAge(int initial_age)
{
    this -> age = initial_age;
}

std::string Person::getFirstName()
{
    return this -> firstName;
}

std::string Person::getLastName()
{
    return this -> lastName;
}

int Person::getAge()
{
    return this -> age;
}
```

main.cpp

```cpp
#include <iostream>
#include "Person.h"

using namespace std;

int main()
{
    Person *pOne = new Person{"Tom", "Thumb", 25};

    cout << "First name of pOne: " << pOne -> getFirstName() << '\n';
    cout << "Last name of pOne: " << pOne -> getLastName() << '\n';
    cout << "Age of pOne: " << pOne -> getAge() << '\n';

    cout << "Memory address of pOne pointer: " << &pOne << '\n';
    cout << "Memory address of object (value of pOne): " << pOne << " - starting address" << '\n';
    cout << "Size of pOne pointer: " << sizeof(pOne) << '\n';
    cout << "Size of pOne object: " << sizeof(*pOne) << '\n';
    pOne++;
    cout << "Memory address of object (value of pOne): " << pOne << " - ending address" << '\n';

    delete pOne;
    
    return 0;
}

// Output:
// First name of pOne: Tom
// Last name of pOne: Thumb
// Age of pOne: 25
// Memory address of pOne pointer: 0x28feb4
// Memory address of object (value of pOne): 0x531d60 - starting address
// Size of pOne pointer: 4
// Size of pOne object: 52
// Memory address of object (value of pOne): 0x531d94 - ending address
// Person destructor called
```
[Code](https://github.com/learning-lab-cpp/cpp-handbook-intermediate/tree/master/src/MemoryManagement/DynamicMemoryAllocationWithClasses)