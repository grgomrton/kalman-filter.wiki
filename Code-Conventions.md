## Interface segregation

```c++
class IMakeSomething { // c#-like naming
public:
  virtual int calculateSomething(int fromThisValue) =0; // list the capabilities this interface provides as pure virtual functions 
  virtual ~IMakeSomething() = default; // end with a virtual destructor which defaults to the default destructor
}
```