## Interface segregation

```c++
class IMakeSomething { // c#-like naming
public:
  virtual int calculateSomething(int fromThisValue) =0; // list the capabilities this interface provides as pure virtual functions 
  virtual ~IMakeSomething() = default; // end with a virtual destructor which defaults to the default destructor
}
```
## Single responsibility
- inherit from interfaces only
- re-use already available logic by encapsulation

### Arguments

| types passed by value         | types passed by reference         |
| ----------------------------- | --------------------------------- |
| `int`                | `const T& // any complex type`      |
| `double`                    |   |
| `bool`            |                                |
| `(char, float, ... )`           |                                   |
| `std::string`            | |

> _Note: **shared pointers** are set aside for now._