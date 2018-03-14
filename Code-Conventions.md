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
| `int lineCount`               | `const std::string& caption`      |
| `double x`                    | `const T& t // any complex type`  |
| `bool isValidated`            |                                   |
| `(char, float, ...            |                                   |
| // primitive types            |                                   |